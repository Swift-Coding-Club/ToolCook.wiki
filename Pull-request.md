## 개요
여러 사람과 협업에 있어서 main(master) 브랜치에 무분별한 접근과 수정을 제한하기위해 Pull request를 사용합니다.

## How to

Branch protection rule 설정은 레포지터리 권한이 Maintain or Admin 인 경우 가능합니다.

> index 바로가기

[Branch protection rule 설정하기](#branch-protection-rule-설정하기) <br>
[다른 사람의 Pull requst 리뷰하기](#다른-사람의-pull-requst-리뷰하기)


### Branch protection rule 설정하기
  
<br>
1. 레포지터리의 Setting 탭 -> 좌측 사이드바 Branches -> Branch protection rule에서 할 수 있습니다. <br>
<img height="300" src="https://user-images.githubusercontent.com/50406861/222907072-87a4619f-a277-4329-92e7-d2cc1e6826ab.png"/>
 
<br>
`Branch protection rule`은 다양하지만, 해당 프로젝트의 경우 <br>

* `Require a pull request before merging` <br>
* `Require approvals` <br>
* `Require conversation resolution before merging` <br>

세 가지를 채택하고있습니다.
  <br>
  <br>

<img height="600" src="https://user-images.githubusercontent.com/50406861/222907315-b886d478-7a29-4bf5-ae3a-26a0704c334e.png"/>



### 다른 사람의 Pull requst 리뷰하기
  
이해하기 쉽게 사진과 함께 설명해보겠습니다. <br>

<img height="400" src="https://user-images.githubusercontent.com/50406861/222907786-0f79fdfe-e676-43cd-8981-d7b53bf4d652.png"/>

현재 `Merging is blocked` 즉, 머지할 수 없는 상황입니다. <br>
위에서부터 하나씩 보겠습니다. <br><br>
`Review required - At least 3 approving reviews are required by reviewers with write access` <br>
`Branch protection rule`에서 인원을 3으로 설정해서 그렇습니다. <br>
현재 JJinuk 이외에는 r`eview&approve`가 없어서 머지할 수 없습니다. <br>

우측 상단에 보이는 `Add your review` 혹은 `File changed` 탭으로 이동합니다
<img height="300" src="https://user-images.githubusercontent.com/50406861/222907959-5bf825dc-b6ae-4f47-b1a1-0cd70cab148a.png"/>


![image](https://user-images.githubusercontent.com/50406861/222908455-48ce5046-e2e3-4f85-91a1-4c22cdfc1834.png)
![image](https://user-images.githubusercontent.com/50406861/222908510-16a57c1a-c2c1-4651-819b-9683c2f81400.png)


리뷰 할 소스코드의 + 버튼을 누르면 됩니다.

`Add single comment` - 말 그래도 1개의 코멘트만 작성합니다(review)


![image](https://user-images.githubusercontent.com/50406861/222908618-cf60f907-5537-45f7-a895-d5327cc15160.png)

`Start review` 이후 코멘트는 `Pending`이 되며, 우측 상단 `Finish your review` 누르면 일괄적으로 코멘트가 작성됩니다. <br>
만약 `Finish your review` 누르지않는다면, `Pending` 된 코멘트들을 표출되지않습니다. <br>


![image](https://user-images.githubusercontent.com/50406861/222909146-303b7250-e2f4-4277-a7b5-2aeb2834b12b.png)

**많이들 헷갈리는 포인트입니다.** <br>
우리 룰은 `review&approve` 였습니다. <br>
여기서 `comment`로 작성하게 되면 `approve` 되지않기에 재차 `approve`를 해주어야합니다. <br>
혹시나 코드의 수정이 필요한 부분은 `request changes`를 해야하며, 꼭 `resolve problem` 버튼을 눌러줘야합니다.

