## UIGraphicsGetCurrentContext(_:_:_:)
> 가변적인 특정 object를 타겟하는 PDF 기반 그래픽 context를 생성

## UIGraphicsGetCurrentContext()
> 현재 graphic context를 리턴한다
*주의* UIGraphicsGetCurrentContext()를 호출하기 전에 UIGraphicsPushContext(_:)를 사용해서 스택에 직접 유효한 context를 push 해야함
***


## UIGraphicsEndPDFContext()
> Closes a PDF graphics context and pops it from the current context stack.
> PDF 다 그렸으면 PDF graphics context를 닫기위해 반드시 호출해야함

## CGPDFDocument

