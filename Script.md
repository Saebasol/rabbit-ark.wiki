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
    return json

async def request_post(url):
    json = await request.post(url, "json", headers={"Accept": "application/json"})
    return json

get_result = asyncio.run(request_get("site-url-here"))
post_result = asyncio.run(request_post("site-url-here"))
```

## Downloader

In order to receive information for downloading from Downloader, you must follow the format below.

### Image

Image information to download.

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

### Info

This class is finally delivered to the downloader.

```py
from rabbitark.utils.default_class import Image, Info

sample_imgs = ["https://www.gstatic.com/webp/gallery/1.jpg","https://www.gstatic.com/webp/gallery/2.jpg"]

img_list = [Image(img) for img in sample_imgs]

Info("sample", img_list)
```

If you need headers when downloading

```py
from rabbitark.utils.default_class import Image, Info

sample_imgs = ["https://www.gstatic.com/webp/gallery/1.jpg","https://www.gstatic.com/webp/gallery/2.jpg"]

img_list = [Image(img) for img in sample_imgs]

headers = {"User-Agent":"Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/83.0.4103.97 Safari/537.36"}

Info("sample", img_list, headers)
```

When downloading multiple

```py
from rabbitark.utils.default_class import Image, Info

1_sample_imgs = ["https://www.gstatic.com/webp/gallery/1.jpg","https://www.gstatic.com/webp/gallery/2.jpg"]
2_sample_imgs = ["https://www.gstatic.com/webp/gallery/3.jpg","https://www.gstatic.com/webp/gallery/4.jpg"]

1_img_list = [Image(img) for img in 1_sample_imgs]
2_img_list = [Image(img) for img in 2_sample_imgs]

[Info("sample1", 1_img_list), Info("sample2", 2_img_list)]
```