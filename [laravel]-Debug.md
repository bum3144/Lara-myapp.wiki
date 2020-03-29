* dd() 도우미 함수  
dd(mixed $var) - 인자로 받은 값을 덤프하고 실행을 멈춘다

* 뷰 디버깅 {{ dd('reached') }}  
뷰 파일의 중간쯤에 이 구문을 넣고 화면을 열어 본다  
에러 페이지가 표시된었다면 dd() 구문보다 위쪽에서 문제가 있다는 뜻  
dd() 구문까지 정상 실행되고 reached 문자열이 찍혔다면 아래쪽에 문제가 있다는 뜻  
문제가 발생하는 쪽의 중간쯤에 다시 이 구문을 넣고 화면을 확인  

* render()   
render() 메서드는 뷰 인스턴스에 저장된 HTML 코드를 출력해 준다  
다음과 같은 코딩에서 GET \articles URL에서 확인한다.  
public function index(){  
    $article = \App\Article::latest()->paginate(3);  
    dd(view('articles.index', compact('articles'))->render());  
    return view('articles.index', compact('articles'));  
}

* toSql()  
컬렉션을 얻는 쿼리일 때는 toSql() 메서드를 이용할 수 있다.  
모델 쿼리에서 get() 메서드를 toSql()로 대체하면 된다.

* 콘솔 디버깅  
아티즌 콘솔 명령 실행 중에 오류를 만날 때는 반드시 라라벨 로그(storage/logs/laravel.log) 파일을 확인해야 한다.  
**콘솔에서 ClassNotFound 예외를 만나면, $ composer dump-autoload --optimize 명령을 수행해서 컴포저의 오토로드 레지시트리를 새로 고침해야 한다.**  

* 외부 컴포넌트 이용  
라라벨 전용 디버그 바 (debug bar) 컴포넌트가 있다