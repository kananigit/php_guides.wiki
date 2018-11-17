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


**PHP 5 File Open/Read/Close**

https://www.w3schools.com/php/php_file_open.asp


**Nextcloud uses PHP streams** and of interest is how they use it for mounting **AWS S3 storage** for their 'File External App'
https://github.com/nextcloud/server/blob/master/apps/files_external/lib/Lib/Storage/AmazonS3.php


