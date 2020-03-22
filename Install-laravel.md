Composer로 myapp 디렉터리에 새로운 라라벨 프로젝트 생성
1. install
`
# --verbose 옵션은 생략가능. 설치 과정을 화면에 자세히 출력하는 옵션
composer create-project laravel/laravel myapp --perfer-deist --verbose
`

2. check
`
cd myapp
php artisan --version
# Laravel Framework version 6.x
`

3. server start
`
php artisan serve
# Laravel development server started on http://localhost:8000/
`