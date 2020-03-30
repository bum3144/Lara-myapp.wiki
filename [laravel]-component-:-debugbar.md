라라벨용 컴포넌트 : 디버그 바 설치  
[git debugbar](https://github.com/barryvdh/laravel-debugbar)

$ composer require barryvdh/laravel-debugbar

> Using version ^3.2 for barryvdh/laravel-debugbar  
> ./composer.json has been updated  
> Loading composer repositories with package information  
> Updating dependencies (including require-dev)  
> Package operations: 2 installs, 0 updates, 0 removals  
>   - Installing maximebf/debugbar (v1.16.1): Downloading (100%)           
>   - Installing barryvdh/laravel-debugbar (v3.2.9): Downloading (100%)    

아티즌의 vendor:publish 명령으로 환경설정, 뷰 파일, 마이그레이션 등 컴포넌트가 제공하는 리소스를 프로젝트로 가져올 수 있다.  
컴포넌트에서 제공하는 리소스를 수정할 것이 아니라면 이 명령은 실행하지 않아도 무방하다.

$ php artisan vendor:publish --provider="Barryvdh\Debugbar\ServiceProvider"  
