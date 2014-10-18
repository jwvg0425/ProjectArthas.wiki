##GameManager

게임 내의 모든 매니저들을 관리하고, 매니저로의 접근점을 제공하는 역할을 한다. 싱글톤 객체로 구현되어있다.

> 메서드

```C++
static GameManager* getInstance();  
InputManager* getInputManagerInstance();  
EffectManager* getEffectManagerInstance();  
ResourceManager* getResourceManagerInstance();  
StageManager* getStageManagerInstance();  
DataManager* getDataManagerInstance();  
```

각 매니저들의 인스턴스를 리턴. 실제 사용시 아래의 매크로를 쓰는 것이 권장됨.

```C++
#define GET_GAME_MANAGER() GameManager::getInstance()
#define GET_INPUT_MANAGER() GameManager::getInstance()->getInputManagerInstance()
#define GET_EFFECT_MANAGER() GameManager::getInstance()->getEffectManagerInstance()
#define GET_RESOURCE_MANAGER() GameManager::getInstance()->getResourceManagerInstance()
#define GET_STAGE_MANAGER() GameManager::getInstance()->getStageManagerInstance()
#define GET_DATA_MANAGER() GameManager::getInstance()->getDataManagerInstance()
```

> 관련 클래스

[DataManager](https://github.com/jwvg0425/ProjectArthas/wiki/DataManager)  
[EffectManager](https://github.com/jwvg0425/ProjectArthas/wiki/EffectManager)  
[InputManager](https://github.com/jwvg0425/ProjectArthas/wiki/InputManager)  
[ResourceManager](https://github.com/jwvg0425/ProjectArthas/wiki/ResourceManager)  
[StageManager](https://github.com/jwvg0425/ProjectArthas/wiki/StageManager)  