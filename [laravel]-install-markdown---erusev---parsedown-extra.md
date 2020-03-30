erusev/parsedown-extra v0.8.0  
An extension of Parsedown that adds support for Markdown Extra.  
[git markdown-extra](https://github.com/erusev/parsedown-extra)

$ composer require "erusev/parsedown-extra: ~0.8.0"  
> _./composer.json has been updated_  
> _Loading composer repositories with package information_  
> _Updating dependencies (including require-dev)_  
> Package operations: 2 installs, 0 updates, 0 removals
>   - Installing erusev/parsedown (1.7.4): Downloading (100%)         
>   - Installing erusev/parsedown-extra (0.8.1): Downloading (100%)  

$ php artisan optimize  

ex)  
routes/web.php  

***
Route::get('markdown', function(){  
    $text = <<<EOT  
    # 마크다운 예제 1  

    이 문서는 [마크다운][1]으로 썼습니다. 화면에는 HTML로 변환되어 출력됩니다.  

    ## 순서 없는 목록  

    - 첫 번째 항목  
    - 두번째 항목[^1]  

    [1]: http://daringfireball.net/projects/markdown  

    [^1]: 두 번째 항목_ http://google.com  
    EOT;  

    return app(ParsedownExtra::class)->text($text);  
});
***

