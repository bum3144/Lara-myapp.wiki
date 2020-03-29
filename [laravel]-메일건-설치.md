* 메일건 가입하기  
[Maingun](https://www.mailgun.com/)  

* 메일건 설치하기  
composer require guzzlehttp/guzzle  

* .env 설정  
MAIL_DRIVER=mailgun  
MAILGUN_DOMAIN={sandmox_RANDOM_NUMBER}.mailgun.org  
MAILGUN_SECRET={key-RANDOM_NUMBER}  

메일건 서비스 설정은 config/services.php 에 담겨있다.  
MAILGUN_DOMAIN, MAILGUN_SECRET은 services.php 에서 읽어가는 설정이다.`