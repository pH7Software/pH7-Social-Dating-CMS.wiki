## Basic Info to Start

* [PHP class helps to retrieve the data from the API natively integrated to pH7CMS](https://github.com/pH7Software/pH7CMS-HTTP-REST-Push-Data)

* If you need to use the API with Java, Swift, Objective-C, please have a look to the [PHP class](https://github.com/pH7Software/pH7CMS-HTTP-REST-Push-Data/blob/master/PH7CMS.class.php) to know how it works and adapt it to another language.

* For security reason, to use the API for your website, you need an API key. It can be found in *~/_protected/app/configs/config.ini* file (`[ph7cms.api]` `private_key`) once you finished the installation of pH7CMS.



* More details about the needed parameters [that the API needs to receive for retrieving the data](https://github.com/pH7Software/pH7CMS-HTTP-REST-Push-Data/blob/fa63246cebaf5d6345fb2b1346f223478c1a9c29/PH7CMS.class.php#L39-L41)


## Add new Endpoints

* You can add new endpoints in by adding new methods into the [User Controller](https://github.com/pH7Software/pH7-Social-Dating-CMS/blob/master/_protected/app/system/modules/api/controllers/UserController.php) of the "api" module.


## How to Call an API endpoint
* You can call a method easily like the following for retrieving the data of a specific user ([user method](https://github.com/pH7Software/pH7-Social-Dating-CMS/blob/62f5038ba0c1f01198bac54f383a9bb13b5faab9/_protected/app/system/modules/api/controllers/UserController.php#L132))


`GET http://YOUR-SITE.com/api/user/user/<ID_NUMBER>/`

Replace "YOUR-SITE.com" by your URL and "`<ID_NUMBER>`" by the ID of the User.


Finally, don't forget to send the following GET/POST API parameters
   * `private_api_key` parameter with your api key as the value <sub>(you api key can be found in your *~/_protected/app/configs/config.ini* file)</sub>
   * `url` parameter with [`ph7cms.com`](https://github.com/pH7Software/pH7CMS-HTTP-REST-Push-Data/blob/fa63246cebaf5d6345fb2b1346f223478c1a9c29/PH7CMS.class.php#L46) as the value

*Depending of the API request called, it can be GET or POST*


## Useful Dev Software

* [Postman](https://www.getpostman.com/)
