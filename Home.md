**PHP Guides**

Understanding Streams in PHP: 
https://www.sitepoint.com/%EF%BB%BFunderstanding-streams-in-php/

Using PHP Streams Effectively: 
https://www.sitepoint.com/using-php-streams-effectively/

icewind/streams: 
https://packagist.org/packages/icewind/streams

          `composer require icewind/streams`

**Streams CallBackWrapper example**

https://github.com/icewind1991/Streams

     <?php

     use \Icewind\Streams\CallBackWrapper;

     require('vendor/autoload.php');

     // get an existing stream to wrap
     $source = fopen('php://temp', 'r+');

     // register the callbacks
     $stream = CallbackWrapper::wrap($source,
	     // read callback
	     function ($count) {
		     echo "read " . $count . "bytes\n";
	     },
	     // write callback
	     function ($data) {
		     echo "wrote '" . $data . "'\n";
	     },
	     // close callback
	     function () {
		     echo "stream closed\n";
	     });

     fwrite($stream, 'some dummy data');

     rewind($stream);
     fread($stream, 5);

     fclose($stream);



**Nextcloud uses PHP streams** and of interest is how they use it for mounting **AWS S3 storage** for their 'File External App'
https://github.com/nextcloud/server/blob/master/apps/files_external/lib/Lib/Storage/AmazonS3.php

    use Icewind\Streams\CallbackWrapper;
    use Icewind\Streams\IteratorDirectory;

**PHP 5 File Open/Read/Close**

https://www.w3schools.com/php/php_file_open.asp

https://www.javatpoint.com/php-open-file

File Modes:
Adding a **'b'** to a file mode may be a good idea if you do I/O to a binary file and expect that your program may be ported to non-UNIX environments.

You should use **"r"** for opening text files. Different operating systems have slightly different ways of storing text, and this will perform the correct translations so that you don't need to know about the idiosyncracies of the local operating system.

You should use **"rb"** if you're opening non-text files, because in this case, the translations are not appropriate.

Stackoverflow forum on the file mode **"c"**  :  https://stackoverflow.com/questions/19757239/when-is-a-special-lock-file-or-opening-file-in-c-mode-necessary-with-php-flock



