# Cocos2d-x Animation

## Animation 기본
애니메이션은 어린 시절 즐겨보던 만화와 같은 원리입니다. 그림을 빠른 속도로 조금씩 바꿔가며 움직이는 것처럼 보여주는 것이죠. 

애니메이션에서 기본적인 개념은 Sprite, Animate, Animation, SpriteFrame이 있습니다. 이 네 가지를 잘 구분하는 것이 중요한데요. Sprite는 이때까지 잘 써와서 아시겠지만 Image Texture정보를 담고 있는 객체입니다. Animate는 Animation을 인자로 받아서 수행하는 역할을 합니다. Animation은 이미지 전환에 필요한 SpriteFrame들을 묶어둔 객체입니다. 마지막으로 SpriteFrame은 애니메이션의 매 프레임에서 어떤 이미지(틀)를 보여줄 것인지에 대한 정보를 저장하는 객체입니다.

그래서 엄연히 Sprite와 SpriteFrame는 다른 것입니다. Sprite는 addChild를 할 경우 화면 나타나지만 SpriteFrame은 Animation에만 쓰이기 때문에 그 자체만으로는 Layer에서 이미지를 나타낼 수 없습니다.

이 기본 개념을 그림으로 보면 아래와 같습니다.  
![](https://raw.githubusercontent.com/WooJaeWoo/Smith-box/master/HTML/image/06_animation.PNG)

###  　

> Example 1

기본적인 애니메이션 구현 코드입니다. 크기가 50*80인 걷기 이미지에 대한 애니메이션입니다.
 ```C++
//기본 Sprite
Sprite* smithSprite = Sprite::create("smith.png");

//Animation Frame이 될 SpriteFrame에 파일을 담고, 크기를 지정합니다.
SpriteFrame* smithSpriteFrame1 = SpriteFrame::create("smith_Walk01.png", Rect(0, 0, 50, 80));
SpriteFrame* smithSpriteFrame2 = SpriteFrame::create("smith_Walk02.png", Rect(0, 0, 50, 80));
SpriteFrame* smithSpriteFrame3 = SpriteFrame::create("smith_Walk03.png", Rect(0, 0, 50, 80));
SpriteFrame* smithSpriteFrame4 = SpriteFrame::create("smith_Walk04.png", Rect(0, 0, 50, 80));
SpriteFrame* smithSpriteFrame5 = SpriteFrame::create("smith_Walk05.png", Rect(0, 0, 50, 80));

//Animation을 생성하고 Frame사이 Delay를 설정하고 SpriteFrame들을 붙입니다.
Animation* animation = Animation::create();
animation->setDelayPerUnit(0.2f);
animation->addSpriteFrame(smithSpriteFrame1);
animation->addSpriteFrame(smithSpriteFrame2);
animation->addSpriteFrame(smithSpriteFrame3);
animation->addSpriteFrame(smithSpriteFrame4);
animation->addSpriteFrame(smithSpriteFrame5);
this->addChild(smithSprite);
 ```


###  　