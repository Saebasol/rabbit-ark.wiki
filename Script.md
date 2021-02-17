This topic explains how to implement a custom extractor.

## Request

There is a [module](https://github.com/Saebasol/rabbit-ark/blob/main/rabbitark/utils/request.py) that simply wraps ``aiohttp`` in the package.

It can also be used by inheriting.

If you do not want to use the module, you can import and use ``aiohttp`` separately.

### Example

```py
import asyncio

from rabbitark.utils import Requester

request = Requester()

async def request_get(url):
    json = await request.get(url, "text")
    return json.body

async def request_post(url):
    json = await request.post(url, "json", headers={"Accept": "application/json"})
    return json.body

get_result = asyncio.run(request_get("site-url-here"))
post_result = asyncio.run(request_post("site-url-here"))
```

## Downloader

In order to receive information for downloading from Downloader, you must follow the format below.

### Image

Image information to download.

#### Example

If there is no file name, it is taken from the url

```py
from rabbitark.utils.default_class import Image

sample_imgs = ["https://www.gstatic.com/webp/gallery/1.jpg","https://www.gstatic.com/webp/gallery/2.jpg"]

img_list = [Image(img) for img in sample_imgs]
```

If you want to specify a file name

```py
from rabbitark.utils.default_class import Image

sample_imgs = ["https://www.gstatic.com/webp/gallery/1.jpg", "https://www.gstatic.com/webp/gallery/2.jpg"]

img_list = []
i = 0

for img in sample_imgs:
    i+=1
    img_list.append(Image(img, f"{i}.jpg"))
```

### DownloadInfo

This class is finally delivered to the downloader.

#### Example

Normally request if header is not received

```py
from rabbitark.utils.default_class import Image, DownloadInfo

sample_imgs = ["https://www.gstatic.com/webp/gallery/1.jpg","https://www.gstatic.com/webp/gallery/2.jpg"]

img_list = [Image(img) for img in sample_imgs]

DownloadInfo(img_list,"sample")
```

If you need headers when downloading

```py
from rabbitark.utils.default_class import Image, DownloadInfo

sample_imgs = ["https://www.gstatic.com/webp/gallery/1.jpg","https://www.gstatic.com/webp/gallery/2.jpg"]

img_list = [Image(img) for img in sample_imgs]

headers = {"User-Agent":"Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/83.0.4103.97 Safari/537.36"}

DownloadInfo(img_list, "sample", headers)
```

When downloading multiple

```py
from rabbitark.utils.default_class import Image, DownloadInfo

one_sample_imgs = ["https://www.gstatic.com/webp/gallery/1.jpg","https://www.gstatic.com/webp/gallery/2.jpg"]
two_sample_imgs = ["https://www.gstatic.com/webp/gallery/3.jpg","https://www.gstatic.com/webp/gallery/4.jpg"]

one_img_list = [Image(img) for img in one_sample_imgs]
two_img_list = [Image(img) for img in two_sample_imgs]

[DownloadInfo(one_img_list, "sample"), DownloadInfo(two_img_list, "sample")]
```

### function

This is a function called by the downloader.

#### Example

This function is called when a single download from the downloader.

```py
from rabbitark.utils.default_class import Image, DownloadInfo

sample_imgs = ["https://www.gstatic.com/webp/gallery/1.jpg","https://www.gstatic.com/webp/gallery/2.jpg"]

img_list = [Image(img) for img in sample_imgs]

class Sample:
    # Originally, this parameter contains the parameter value required for download. (URL, etc)
    # You can see at https://github.com/Saebasol/rabbit-ark/blob/main/rabbitark/rabbitark.py#L14
    async def extractor_download(self, *args, **kwargs) -> Info:
        return DownloadInfo(img_list, "sample")
```

This function is called when downloading multiple files from the downloader.

```py
from rabbitark.utils.default_class import Image, DownloadInfo

one_sample_imgs = ["https://www.gstatic.com/webp/gallery/1.jpg","https://www.gstatic.com/webp/gallery/2.jpg"]
two_sample_imgs = ["https://www.gstatic.com/webp/gallery/3.jpg","https://www.gstatic.com/webp/gallery/4.jpg"]

one_img_list = [Image(img) for img in one_sample_imgs]
two_img_list = [Image(img) for img in two_sample_imgs]

info_list = [DownloadInfo(one_img_list, "sample"), DownloadInfo(two_img_list, "sample")]

class Sample:
    # Originally, this parameter contains the parameter value required for download. (URL, etc)
    # You can see at https://github.com/Saebasol/rabbit-ark/blob/main/rabbitark/rabbitark.py#L14
    async def multiple_extractor_download(self, *args, **kwargs):
        for info in info_list:
            yield info
```


## register

This is a function for register dynamic modules.

### Example

```py
from rabbitark.utils.default_class import Image, DownloadInfo
from rabbitark.rabbitark import RabbitArk

sample_imgs = ["https://www.gstatic.com/webp/gallery/1.jpg","https://www.gstatic.com/webp/gallery/2.jpg"]

img_list = [Image(img) for img in sample_imgs]

@RabbitArk.register("sample")
class Sample:
    # Originally, this parameter contains the parameter value required for download. (URL, etc)
    # You can see at https://github.com/Saebasol/rabbit-ark/blob/main/rabbitark/rabbitark.py#L14
    async def extractor_download(self, *args, **kwargs) -> Info:
        return DownloadInfo(img_list, "sample")


```

## Run

Load the module and download the image according to the script

### Example

#### Windows
```sh
python -m rabbitark --custom_extractor "your_module_path.py" extractor_name
```

#### Linux
```sh
python3 -m rabbitark --custom_extractor "your_module_path.py" extractor_name
```

Finish!
