예를 들어,  text form에서 



1111

2222

<script>alert('Hello');</script>



라고 내용이 입력되었을 때

{{ messeage }}의 경우

1111 2222 <script>alert('Hello');</script>



{!! messeage !!}의경우

1111 2222 alert('Hello');



{!! nl2br(messeage) !!}의경우

1111

2222

alert('Hello');



{!! nl2br(e(messeage)) !!}의경우

1111

2222

<script>alert('Hello');</script>



라고 뜹니다.

입력된 내용에서 줄바꿈이 유지되길 원할 때 쓰면 좋을것 같네요