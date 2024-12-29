# Notice
In order to use Image Generation, a webhost is required to host the images for discord to show them.<br>
This can be done locally on the server using the plugin [WebServer](https://polymart.org/resource/spigot-webserver-for-minecraft.2351) (which DiscordChat's generation is built to support, and works beautifully on 1.21 still)<br>
see [Local Image Hosting](https://github.com/Valorless/DiscordChat/wiki/Hosting-&-Image-Generation#local-image-hosting)

Or by using a separate hosting with an upload PHP script.<br>
see [Remote Image Hosting](https://github.com/Valorless/DiscordChat/wiki/Hosting-&-Image-Generation#remote-image-hosting)

# Introduction
DiscordChat can generate and send images of items or inventories to discord, for players to share their items.<br>
This is typically combined with a plugin like [InteractiveChat](https://www.spigotmc.org/resources/interactivechat-show-items-inventory-in-chat-custom-chat-keywords-bungee-velocity-support.75870/), as this feature was created for that purpose.

Sharing an item with `[item]` or `[i]`, will generate a simple text image of the item's tooltip.<br>
And sharing an inventory with `[inv]` or `[ender]`, will generate a container with the items in it.
![Inventory Example](https://github.com/Valorless/DiscordChat/blob/main/.github/99c77f42-75a7-423b-a49f-13602432c72b.png?raw=true)

Custom textures are supported, see [Custom Item Textures](https://github.com/Valorless/DiscordChat/wiki/Hosting-&-Image-Generation#custom-item-textures)

# Local Image Hosting
Using the WebServer plugin to set up a "website" on your server, which the plugin can use to show images on Discord.<br>
_An internal cleanup feature is added, so your storage won't fill up with generated images._

After settting up WebServer, we gotta set up DiscordChat.<br>
These are the main values we have to set:
### config.yml
```yml
# Webserver used for image generation storage, to use on discord.
webserver:
 # Main domain
 url: 'http://server-ip:web-port/'
 # Additional to url, location of the generated media.
 # Always end with /
 media-location: 'media/generated/'

# Save images on the server instead of the webserver?
# If saved locally, change webserver to the server's ip, except upload-url.
save-locally: true

# Location for saving images, if save-locally is true.
# Will always be saved in the plugin folder of "WebServer".
save-location: '/public_html/media/generated/'
```
webserver.url example: `http://22.563.64.44:25371/`<br>
_(No https unless you have a certificate, but wont be needed for this)_<br>
_(if using 80 or 8080 as port, no need for :80 or :8080 in the url; but most Minecraft server hosts wont allow this port)_

# Remote Image Hosting
In order to upload the images to a remote hosting, we'll need a PHP script to handle the requests sent from DiscordChat.

This script will save the files received onto the hosting in a folder called "generated", located in the same directory as the script.<br>
_with an optional logging function, containing the status, file name, and ip it came from._

## upload.php
```php
<?php
// Your secret-key from config.yml
$secretkey = "AwesomeCoolKey";

// Check if the method is POST.
if($_SERVER['REQUEST_METHOD'] === 'POST') {
    // Validate if the key exists and is correct.
    if (isset($_POST['key']) && $_POST['key'] === $secretkey) {
        // Check if the request contains an image.
        if (isset($_FILES['image'])) {
            $targetDir = "generated/";
            
            // Ensure the target directory exists.
            if (!is_dir($targetDir)) {
                mkdir($targetDir, 0755, true);
            }
            
            // Prepare file path and name.
            $targetFile = $targetDir . basename($_FILES["image"]["name"] . ".png");
            
            // Validate the uploaded file
            $fileType = mime_content_type($_FILES["image"]["tmp_name"]);
            $allowedTypes = ["image/png", "image/jpeg", "image/gif"];
            if (!in_array($fileType, $allowedTypes)) {
                http_response_code(415); // Unsupported Media Type
                echo "Invalid file type.";
                exit;
            }
        
            // Move the uploaded file
            if (move_uploaded_file($_FILES["image"]["tmp_name"], $targetFile)) {
                http_response_code(201); // Created
                echo "Image uploaded successfully: " . $targetFile;
                // Log debug message to a file. Uncomment to use.
                //file_put_contents('debug.log', "Uploaded: " . $targetFile . PHP_EOL . $_SERVER['REMOTE_ADDR'], FILE_APPEND);
            } else {
                http_response_code(500); // Internal Server Error
                echo "Failed to upload the image.";
                // Log debug message to a file. Uncomment to use.
                //file_put_contents('debug.log', "Failed: " . $targetFile . PHP_EOL . $_SERVER['REMOTE_ADDR'], FILE_APPEND);
            }
        } else {
            http_response_code(400); // Bad Request
            echo "Invalid request.";
        }
    } else {
        http_response_code(403); // Forbidden
        echo "Rejected.";
        // Log debug message to a file. Uncomment to use.
        //file_put_contents('debug.log', "Rejected: " . $targetFile . PHP_EOL . $_SERVER['REMOTE_ADDR'], FILE_APPEND);
    }
} else {
    http_response_code(405); // Method Not Allowed
}
?>
```

Dont forget to change config.yml to point to the location of upload.php and the "generated" folder to fetch images.

## config.yml
```yml
# Webserver used for image generation storage, to use on discord.
webserver:
 # Link to the upload.php file
 upload-url: 'https://domain.net/media/upload.php'
 # Your super secret key, used to validate uploads.
 secret-key: 'AwesomeCoolKey'
 # Main domain
 url: 'https://domain.net/'
 # Additional to url, location of the generated media.
 # Always end with /
 media-location: 'media/generated/'
```

_(secret-key is always sent, so its up to your upload.php script whether to use it or not._

# Custom Item Textures
Generated inventories can generate items with custom textures, if they're defined in the plugin's data folder.<br>
This function uses specifically CustomModelData to fetch the custom png texture.

## Example
Say I have a custom texture for raw gold, which I use as a coin currency.<br>
I can then put a copy of this png file into `../plugins/DiscordChat/custom/`, with the file name `raw_gold-90010.png`.

## How to add custom textures
Create a new folder in the plugins data folder `../plugins/DiscordChat/`, called "custom" (`../plugins/DiscordChat/custom/`)<br>

In this new folder we can put our custom textures, with specific names so DiscordChat knows what to look for.

### File Name Formatting
PNG files in this folder are always in lowercase, and in the following format: `material-modeldata` (i.e. bread-99999.png)<br>
Items with spaces such as Netherite Axe will be `netherite_axe`.

You can find an item's material ID on the Minecraft Wiki: https://minecraft.wiki/w/Netherite_Axe#ID

# Missing Textures
DiscordChat contains rendered images of items and blocks, and are not dynamically rendered by the plugin itself.

DiscordChat has images generated for 1.20.4 and 1.21.1.<br>
Since material IDs change from version to version, some renders may be missing.

Textures are loaded and cached on startup.<br>
If any textures are missing, an error is thrown is the console, and a file is generated in `../plugins/DiscordChat/` named `missing_resources.txt`.

# Texture Extraction (Python - Optional)
First, these extractors are not perfect, as I don't really use Python.<br>
Not everything is extracted, and the "missing_files.txt" log can be slightly misleading.

Available Scripts:
- [Version 1](https://github.com/Valorless/DiscordChat/blob/main/.github/python/extract.py)<br>Simple search/extract
- [Version 2](https://github.com/Valorless/DiscordChat/blob/main/.github/python/extract2.py)<br>v1 with added "guessing" and logging.
- [Version 3](https://github.com/Valorless/DiscordChat/blob/main/.github/python/extract3.py)<br>v2 with correct bow/crossbow fetching & image cropping for animations.<br>Requires Pillow, see [What is Pillow, and how to get.](https://github.com/Valorless/DiscordChat/wiki/Hosting-&-Image-Generation#what-is-pillow-and-how-to-get)
- [Version 4](https://github.com/Valorless/DiscordChat/blob/main/.github/python/extract4.py)<br>v3 with the ability to resolve namespaces other than `minecraft`, but unable to fetch all textures due to something broken.<br>Requires Pillow, see [What is Pillow, and how to get.](https://github.com/Valorless/DiscordChat/wiki/Hosting-&-Image-Generation#what-is-pillow-and-how-to-get)

I recommend to use both v3 and v4 after each other.<br>
v3 to fetch all textures in the `minecraft` namespace, and v4 for the rest.

## Folder Layout
The scripts will be placed in any folder, which will act as the "root" folder.<br>
The resourcepack is put into a folder in the root called "pack".<br>
(Extracted, not zipped)

The root should look something like this:<br>
![](https://github.com/Valorless/DiscordChat/blob/main/.github/texture-extraction.png?raw=true)

## What is Pillow, and how to get.
Pillow is a popular Python library for working with images. It's an updated and maintained fork of the older Python Imaging Library (PIL), which is no longer actively developed. Pillow provides tools for image processing, manipulation, and file format conversions.

### Installing Pillow
To install Pillow, you can use Python's package manager "pip". Here's how:

1. Run the following command in the Windows Command Prompt. (Win + R, then type "cmd")
```cmd
pip install pillow
```

2. Verify Pillow was installed successfully.
```cmd
python -m pip show pillow
```

3. Done.