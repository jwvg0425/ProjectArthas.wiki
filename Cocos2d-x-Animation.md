# Cocos2d-x Animation

## Animation 기본
애니메이션은 어린 시절 즐겨보던 만화와 같은 원리입니다. 그림을 빠른 속도로 조금씩 바꿔가며 움직이는 것처럼 보여주는 것이죠. 

액션은 스프라이트 생성과 동일하게 애니메이션을 생성합니다. 아래와 같이 생성할 때는 어떤 움직임으로 움직일 것인지 Action Type을 지정해줘야 합니다. Action Type에 따라 다양한 움직임을 지정할 수 있습니다. Action에 필요한 인자들을 입력해주면 액션 생성이 끝납니다.

auto action = (Action Type)::create((Arguments));

create 후 해당 스프라이트에 runAction으로 붙여주기만 하면 지정한 Action Type에 맞게 움직입니다.

> Example 1

현재 위치에서 2초동안 좌표 (100, 100)으로 catSprite가 이동하는 예시입니다.
 ```C++
Sprite* smithSprite = Sprite::create("smith.png");
this->addChild(catSprite);

auto action = MoveTo::create(2, Point(100, 100));
smithSprite->runAction(action);
 ```

###  　