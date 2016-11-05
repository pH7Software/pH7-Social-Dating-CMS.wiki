## Basic Info to Start

* [https://github.com/pH7Software/pH7CMS-HTTP-REST-Push-Data](PHP class helps to retrieve the data from the API (natively integrated to pH7CMS)

* If you need to use the API with Java, Swift, Objective-C, please have a look to the [PHP class](https://github.com/pH7Software/pH7CMS-HTTP-REST-Push-Data/blob/master/PH7CMS.class.php) to know how it works and adapt it to another language.

* For security reason, to use the API for your website, you need an API key. It can be found in *~/_protected/app/configs/config.ini* file once you finished the installation of pH7CMS.

* More details about the needed parameters [https://github.com/pH7Software/pH7CMS-HTTP-REST-Push-Data/blob/fa63246cebaf5d6345fb2b1346f223478c1a9c29/PH7CMS.class.php#L39-L41](that the API needs to receive for retrieving the data)


## Add new Endpoints

* You can add new endpoints in by adding new methods into the [User Controller](https://github.com/pH7Software/pH7-Social-Dating-CMS/blob/master/_protected/app/system/modules/api/controllers/UserController.php) of the "api" module.