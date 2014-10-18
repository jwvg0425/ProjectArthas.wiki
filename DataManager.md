##DataManager

외부 파일로부터 데이터를 읽어오고 저장하는 역할을 담당하는 매니저다. 


> 매크로

```C++
#define MODULES_FILE_NAME "Data\\Stage\\moduleList.mld"
#define FLOOR_FILE_NAME "Data\\Stage\\floorData.fdd"
#define MODULE_BASE_WIDTH 20
#define MODULE_BASE_HEIGHT 20
```

* MODULES_FILE_NAME  
 모듈 데이터가 저장된 파일의 경로를 나타내는 매크로다.
* FLOOR_FILE_NAME  
 각 플로어의 데이터가 저장된 파일의 경로를 나타내는 매크로다.
* MODULE_BASE_WIDTH, MODULE_BASE_HEIGHT  
 모듈 하나의 너비와 높이가 얼마인지를 나타내는 값이다.

> 관련 자료형

아래 자료형들의 모든 y좌표축은 cocos2d의 좌표계(위로 갈수록 y값이 증가하는 방식)을 따른다.

```C++
struct StageModuleData
{
	int width, height;
	std::vector<int> data;
};

struct StageData
{
	int x, y;
	int width, height;
	std::map<int, ObjectType> data;

	StageData(){}
	~StageData(){}
};

struct FloorData
{
	int width, height;
	int stageNum;
	std::vector<int> data;

	FloorData(){}
	~FloorData(){}
};
```

* StageModuleData  
 width, height값은 각각 해당 모듈의 높이, 너비를 나타내는 값이고, vector로 저장된 data는 Module을 구성하는 값(오브젝트 타입)을 저장하고 있다. 해당 모듈의 x,y 위치에 어떤 오브젝트가 존재하는지 data[y*width + x]로 구할 수 있다.
* StageData  
 x,y 값은 이 Stage가 전체 Floor에서 몇 번째 칸에 있는지를 나타낸다. width, height 값은 Object 개수 기준으로 이 stage의 너비와 높이를 나타낸다.map으로 저장된 data는 StageModuleData와 마찬가지로 이 Stage의 x,y 위치에 어떤 오브젝트가 존재하는지를 저장하고 있다.
* FloorData
 width, height 값은 모듈 개수 기준 해당 층의 너비와 높이를 나타내며, stageNum은 해당 층에 존재하는 Stage의 개수를 나타낸다. data는 해당 Floor의 x,y좌표에 몇번 방이 위치하는지를 저장하고 있다. 번호가 0이면 방이 존재하지 않는 것이며 0 외의 값이면 해당 번호의 방이 존재하는 것이다.

> 메서드

* init()  
  ```C++
  bool init(); 
  ```
  자신의 모든 멤버를 초기화한다. 기본적으로 GameManager에서 인스턴스 생성시 자동 호출하므로 처음에 따로 초기화해줄 필요는 없다.

* initModuleData(), initFloorData()
  ```C++
  bool initModuleData();
  bool initFloorData();
  ```
  initModuleData는 파일로부터 각 모듈의 내용을 읽어와서 저장하며, initFloorData()는 이 모듈데이터 및 각 플로어의 데이터(방 개수, 방의 최대 크기 등)를 바탕으로 전체 맵을 랜덤하게 생성하여 저장한다.

* getFloorData(), getShakeFloorData()
  ```C++
  bool getFloorData(int currentFloor, FloorData* floorData, std::vector<StageData>* stageData);
  bool getShakeFloorData(int currentFloor, FloorData* floorData, std::vector<StageData>* stageData);
  ```
  인자로 넘어온 currentFloor의 층 구성 정보 및 해당 층에 존재하는 각 방의 정보들을 모두 돌려준다. 인자로 넘어온 floorData와 stageData에 각각 저장한다. floorData, stageData는 쓰는 쪽에서 미리 생성하여 그 주소값을 넘겨줘야 함.  
  getShakeFloorData함수는 getFloorData함수와 비슷하나 이미 존재하는 방들의 배열을 모두 섞어서 새롭게 배치하여 돌려준다는 점이 다르다.


