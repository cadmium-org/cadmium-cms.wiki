### System requirements

 - Apache web server (mod_rewrite module required).
 - PHP 7.0 or higher (Multibyte String, GD, SimpleXML extensions required).
 - MySQL database.

### Common installation

 1. Download the [latest version](https://github.com/cadmium-org/cadmium-cms/releases) of Cadmium CMS and unzip it.
 2. Upload contents of ***www*** directory into root directory of your web server.
 3. CHMOD directories ***/engine/System/Data*** and ***/uploads*** to 755 (or 777).
 4. Create MySQL database.
 5. Go to ***your-site.com/install.php*** and follow installation instructions.

### Installing in a subdirectory

This guide describes installing in a subdirectory named ***/custom/dir***.

 1. Download the [latest version](https://github.com/cadmium-org/cadmium-cms/releases) of Cadmium CMS and unzip it.
 2. Open main ***.htaccess*** file and edit two lines of the file.
  - Replace `SetEnv INSTALL_PATH /` with `SetEnv INSTALL_PATH /custom/dir`
  - Replace `RewriteBase /` with `RewriteBase /custom/dir`
 3. Upload contents of ***www*** directory into ***/custom/dir*** directory on your server.
 4. CHMOD directories ***/custom/dir/engine/System/Data*** and ***/custom/dir/uploads*** to 755 (or 777).
 5. Create MySQL database.
 6. Go to ***your-site.com/custom/dir/install.php*** and follow installation instructions.