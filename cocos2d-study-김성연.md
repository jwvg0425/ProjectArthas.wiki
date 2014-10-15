# cocos2d-x에서 Sound와 View에 대한 내용이다. 

## 1.Sound
* Sound는 배경음과 효과음으로 나뉜다.

* cocos2d-x에서 Sound를 사용하기 위해서는 2가지 설정이 필요하다.
```C++
  #include "SimpleAudioEngine.h" 

  using namespace CocosDenshion;
```
* Sound는 사용하기 전에 preload 할 수 있다. 
* Sound는 setBackgroundMusicVolume, setEffectsVolume 등이 있지만 내부 구현이 되어 있지 않다. 
- 따라서 게임 내부에서 사운드 조절이 필요하면 fmod등의 라이브러리를 사용하도록 하자. 
- 작년 팀 중 fmod에 대한 내용을 정리해 놓은 것을 링크해 놓는다. 
https://github.com/trizdreaming/oldboy/wiki/1%EC%A3%BC%EC%B0%A8-%ED%95%99%EC%8A%B5

 - preload의 장점은 출력할 때 로딩하지 않아 게임 중간에 로딩을 줄일 수 있다는 것이다. 방식은 아래와 같다

```C++
  SimpleAudioEngine::getInstance()->preloadBackgroundMusic(const char *pszFilePath);
  SimpleAudioEngine::getInstance()->preloadEffect(const char *pszFilePath);
```
 - 사운드를 위한 메모리풀에 제한이 있으므로 더 이상 사용하지 않을 사운드는 메모리 풀에서 제거해줘야한다
 - 배경음 같은 경우 stopBackgroundMusic(true)와 같이 전달하면 배경음이 멈추면서 메모리 풀에서도 자동 제거 된다.
 - true를 전달하지 않고 stopBackgroundMusic()와 같이 사용하면 배경음만 멈추고 메모리에는 남아 있다.
 - 효과음은 SimpleAudioEngine::getInstance()->unloadEffect(const char *pszFilePath);를 통해 제거 한다. 

### 배경음
* 배경음 출력의 방식은 아래와 같다
```C++
  SimpleAudioEngine::getInstance()->playBackgroundMusic(const char *pszFilePath);
  SimpleAudioEngine::getInstance()->playBackgroundMusic(const char *pszFilePath, bool bLoop);
```
* 두 번째 함수의 매개변수 bLoop에 true를 전달해서 배경음을 반복할 수 있다. default는 false로 반복 되지 않음을 나타낸다.
* 배경음은 한 번에 한 개만 출력 된다. 

### 효과음
* 효과음은 재생할 때 각 효과음의 고유 ID값을 받을 수 있다. 
* 이 ID를 이용해 각 효과음을 제어할 수 있다. 
```C++
  int soundId =  SimpleAudioEngine::getInstance()->playEffect(const char *pszFilePath);
```
* Sound를 일시정지 시키려면 위에서 획득한 아이디를 이용해 다음과 같이 이용하면 된다.
```C++
  SimpleAudioEngine::getInstance()->pauseEffect(soundId);
//다시 해당 효과음을 재생시키려면
   SimpleAudioEngine::getInstance()->resumeEffect(soundId);
```



