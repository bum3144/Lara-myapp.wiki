Composer로 myapp 디렉터리에 새로운 라라벨 프로젝트 생성
1. install

--verbose 옵션은 생략가능. 설치 과정을 화면에 자세히 출력하는 옵션
$ composer create-project laravel/laravel myapp --perfer-deist --verbose


2. check

$ cd myapp
$ php artisan --version
Laravel Framework version 6.x
- 다운로드한 소스 코드는 의존하는 컴포넌트를 설치해야 한다.
$ composer install


3. server start

$ php artisan serve
Laravel development server started on http://localhost:8000/
- 8000 포트를 이미 사용하고 있다면 다른 포트를 사용한다.
$ php artisan serve --port= 다른 포트 번호


4. Key:generate

$ php artisan key:generate
