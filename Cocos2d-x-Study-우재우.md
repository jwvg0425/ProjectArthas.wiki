# Cocos2d-x Action

## Action 기본
Cocos2d-x에서 스프라이트를 움직이는 Action에 대해 알아보겠습니다.

액션은 스프라이트 생성과 동일하게 애니메이션을 생성합니다. 아래와 같이 생성할 때는 어떤 움직임으로 움직일 것인지 Action Type을 지정해줘야 합니다. Action Type에 따라 다양한 움직임을 지정할 수 있습니다. Action에 필요한 인자들을 입력해주면 액션 생성이 끝납니다.

auto action = (Action Type)::create((Arguments));

create 후 해당 스프라이트에 runAction으로 붙여주기만 하면 지정한 Action Type에 맞게 움직입니다.
###  　
### Example 1
현재 위치에서 2초동안 좌표 (100, 100)으로 catSprite가 이동하는 예시입니다.
 ```C++
Sprite* catSprite = Sprite::create("cat.png");
this->addChild(catSprite);

auto action = MoveTo::create(2, Point(100, 100));
catSprite->runAction(action);
 ```

###  　
Action에서 사용할 수 있는 기본 액션의 종류는 다음과 같습니다. 
### Position
MoveBy
MoveTo
JumpBy
JumpTo
EaseIn
EaseOut
EaseInOut
BezierBy
BezierTo
Place
### Scale
ScaleBy
ScaleTo
### Rotation
RotateBy
RotateTo
### Visibility
Show
Hide
Blink
ToggleVisibility
### Opacity
FadeIn
FadeOut
FadeTo
### Color
TintBy
TintTo
###  　
## Action Sequence
액션들을 순차적으로 실행할 수도 있습니다. Sequence를 이용하면 여러 개의 액션으로 묶을 수 있습니다.

auto sequenceAction = Sequence::create(action1, action2, action3, ..., NULL);
Sequence를 생성할 때 마지막 NULL은 모든 action이 끝나는 신호 정도라고 생각하시고 써주시면 됩니다.
cocos2d::Vector<cocos2d::FiniteTimeAction>
Example 2
catSprite를 1초동안 (100, 100)으로 옮긴 뒤, 2초동안 (200, 200)으로 이동시키는 예시입니다.
 ```C++
auto action1 = MoveTo::create(1, Point(100, 100));
auto action2 = MoveTo::create(2, Point(200, 200));
auto sequenceAction = Sequence::create(action1, action2, NULL);
catSprite->runAction(sequenceAction);
 ```

###  　
***
### 　
# Cocos2d-x Animation