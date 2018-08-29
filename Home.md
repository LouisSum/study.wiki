## 源码分析之Hub上指向同一镜像的多标签被同时删除

`Harbor`作为一个企业级的Docker Registry镜像管理服务，在存储和分发docker镜像方面提供了更好的性能和安全。镜像的存储仍然是通过官方的docker registry服务去完成，harbor在此基础之上新增`ui`、`jobservice`等组件扩展了用户权限管理、镜像资源同步（复制）等功能，从而提高registry的服务效率。然而，当用户想要在Hub上删除镜像的某一tag时，常常会遇到这样的困惑：`指向同一镜像的所有tag均会被删除`。下面，我们就来探讨一下造成这个现象的本质原因是什么。
# 1. Docker image的存储机制
## 1.1  image的构成

![image构成](/uploads/31e956f6350ce07635b81a1b123d19c7/image构成.jpg)

一个image由`image index`(可选)、`manifest`、`image config`和`layers`四部分构成。

`layers`：包含文件属性和数据。image由多个layer构成，一旦文件出现修改，则将修改的数据和属性打包成一个新的layer并置于`top layer`之上，通过`commit`保存为新的image。

`image config`：一个描述image的json文件，包括`cpu`、`os`、运行`container`的参数等；

`manifest`：一个描述`layers`和`image config`的json文件，其中`config`字段的`digest`值就是该image的`ID`；

`image index`：可选的json文件，相当于一个manifest列表，包含了对image中所有manifest的描述。其实到manifest为止，已经构成了image的完全描述。但是只有加上index文件，才能让该image支持多个平台和多个tag。

## e.g. Manifest
```json
{
  "schemaVersion": 2,
  "config": {
    "mediaType": "application/vnd.oci.image.config.v1+json",
    "size": 7023,
    "digest": "sha256:b5b2b2c507a0944348e0303114d8d93aaaa081732b86451d9bce1f432a537bc7"
  },
  "layers": [
    {
      "mediaType": "application/vnd.oci.image.layer.v1.tar+gzip",
      "size": 32654,
      "digest": "sha256:9834876dcfb05cb167a5c24953eba58c4ac89b1adf57f28f2f9d09af107ee8f0"
    },
    {
      "mediaType": "application/vnd.oci.image.layer.v1.tar+gzip",
      "size": 16724,
      "digest": "sha256:3c3a4604a545cdc127456d94e421cd355bca5b528f4a9c1905b15da2eb4a4c6b"
    },
    {
      "mediaType": "application/vnd.oci.image.layer.v1.tar+gzip",
      "size": 73109,
      "digest": "sha256:ec4b8955958665577945c89419d1af06b5f7636b4ac3da7f12184802ad867736"
    }
  ],
  "annotations": {
    "com.example.key1": "value1",
    "com.example.key2": "value2"
  }
}
```
其中，`Digest`是指对字节hash编码生成的由数字和字母构成的一串字符，来唯一标识文本。在这里，用`digest`来唯一标识`image`，而每一layer也会有各自digest。对于某一image，不管有多少tag，其对应的`digest`应该是相同的。

##  1.2 Pull/Push image
无论是`pull`还是`push` image，其文件系统数据都是存储在registry服务器。当执行`pull`操作时，执行过程为：
* 首先获取image的`manifests`；
* 根据manifests中config的`digest`值，得到`image config`文件；
* 遍历manifests里面的所有`layer`，先根据各自的`digest`在本地寻找对应的`layer`，如果找到，则跳过，否则从registry服务器拉取相应`layer`的压缩包；
* 最后，拼接出完整的`image`。
总结来说，就是先获取`manifests`，然后根据`manifests`拉取`layers`。而`push`过程正好相反，先推各个`layer`到`registry`，然后`upload manifests`。

那么，`image`在registry或者本地是如何存储的呢？
`registry v2 api`提供了诸多方法来实现image的拉取、上传、删除，以及所涉及的认证、授权等，如下表所示。其`rootdirectory`可在registry的config.yml中配置，如`/var/lib/registry`，端口号设为`5000`。

|                  方法                    |               路径           |                 描述              |            |
|                :------:                  |             :------:        |                 :------:          |                       |
|                  GET                      |             /v2/           |                   V2验证           |
|                  GET                      |  /v2/\<name\>/tags/list    |	    通过name获取tag列表       | 
|GET         | /v2/\<name\>/manifests/\<tag\>                            |  通过name和tag获取manifest         |
|PUT          | 	/v2/\<name\>/manifests/\<tag\>	                |通过name和tag提交manifest      |
|DELETE       |	/v2/\<name\>/manifests/\<tag\>               |	通过name和tag删除manifest                        |
|GET | /v2/\<name\>/blobs/\<digest\>           |  通过name和digest获取数据 |
|POST | 	/v2/\<name\>/blob/\<digest\>	|通过name和digest启动上传可恢复数据     |
|DELETE |	/v2/\<name\>/blob/\<digest\>|	通过name和digest删除数据|
|…                                   |	           …              |	                      …              |
 
切换到image存储的目录下，不难发现，每个tag包含image的`digest`，link文件里写入的也是sha256。相当于每个tag都是一个简版image，一个具有多tag的image包括多个{+相互关联+}的image。

```tree
zzs@zzs:~/var/lib/registry/docker/v2/$ 
├── blobs
│   └── sha256
│       ├── 636fcf0bc8246e08d2df4771dc764d35ea50428b8dfaa904773b0707cb4f6303
│       └── 9b8e3ce88f3a2aaa478cfe613632f38d27be5eddaa002a719fa1bfa9ff4f7f63
└── repositories
     └──  ubuntu
           └── ubuntu
                ├── _layers
                ├── _uploads
                └── _manifests
                       ├── revisions
                       └── tags
                              └── r20180705
                                    ├── current
                                    │   └── link
                                    └── index
                                           └── sha256
```


# 2.源码分析
通过以上介绍，我们终于知道，对于多tag镜像删除其中一个tag，该镜像之所以会被删除，是因为各tag之间相互关联，均包含image的digest。当执行delete操作时，首先是根据digest找到对应tag，然后根据repo和tag名，指定对应的url。下面，我们通过源码分析，具体看一下delete的执行过程。
1. 当在web上点击删除某个tag时，后台会调用`ManifestExist(tag string)`方法，通过`HEAD`请求，判断相应的`manifest`是否存在，若存在则返回对应的`digest`；
2. 调用`DeleteManifest(digest string)`方法，通过`http.NewRequest`生成`delete`请求，url为`http://localhost:5000/v2/<reponame>/manifests/<digest>`, 并由`client.Do(req)`提交请求返回结果，生成resp.StatusCode；
3. Registry中`handler`根据`delete`请求，通过`Lookup`返回该`reponame`下`digest`对应的所有tag；
4. 通过`untag`解除所有tag之间的关联，即通过`pathFor(manifestTagPathSpec)`，将删除路径改为`rootdirectory/v2/repositories/<repoName>/_manifests/tags/<tag>`；
5. 调用`StorageDriver`接口中的`Delete(ctx context.Context, path string)`方法, 将`<tag>`及其子文件删除；


![delete_tags](/uploads/7ef7a6d45b6c939a143dc4159b383ec4/delete_tags.jpg)

# 3. 与docker rmi的区别
* 在Hub上删除repo的某一tag时，会将指向同一镜像的所有tag删除，此时很可能出现该repo下的多个tag被删除，甚至该repo也被删除。
* 使用docker rmi删除本地多tag镜像时，仅删除相应tag。但是也分为两种情况：

    \[1\] `docker rmi \<repoName\>:\<tag\>`，删除当前tag，只有最后一个tag被删除时，才会将image删除。

    \[2\]  `docker rmi  -f \<imageID\>`，必须采用强制命令，否则被认为ID冲突，因为该ID被多个repo引用。该命令执行效果与Hub上删除repo某一tag相同。

# Notice!
在harbor的ui上删除整个repo或者仅删除其中某个tag时，仅仅执行的是`soft delete`（软删除），即解除了镜像文件manifest的`映射关系`，只是删除了元数据`metadata`，不会释放空间。repo的相关文件仍存储在registry相应路径下，需要使用registry的`GC机制`，即进入容器执行`registry garbage-collect config.yml`命令来删除未被引用的层数据。



