# 🤖 ROS package 의존성 추가

<aside>
💻 패키지 생성할 때 의존성을 추가하여 설치가 가능하다.

`catkin_create_pkg {PKG_NAME} [dependency1] [dependency2] ...` 

패키지 생성 후 의존성을 추가하고 싶은 상황에는 어떻게 해야할까 ?

</aside>

### 1. 해당 패키지 경로로 이동하여 pakage.xml 파일을 편집한다.

 `$ vi package.xml` 

### 2. <buildtool_depend>catkin</buildtool_depend> 아래에 코드를 추가한다.

```bash
<build_depend>의존성</build_depend>
<exec_depend>의존성</exec_depend>
```

### 3.`rospack depend1 {PKG_NAME}` 을 사용하여 패키지에 의존성이 추가되었는지 확인한다.



# 🤖 ROS : publisher 의 메시지는 subscriber 가 사용하지 않으면 사라지나 ?

<aside>
💻 **문제의식 : 발행 된 publisher 의 토픽은 subscriber 가 사용하지 않으면 사라지나 ?**

publisher 와 subscriber 의 일반적인 구조는 publisher 가 토픽을 발행하면 subscriber 가 그걸 가져다 쓰는것이다. 근데 publisher 는 1초에 한 번씩 발행하는데, subscriber 는 10초에 한번 가져다 쓰는일이 있을것이다. 

그렇다면, publisher 의 메시지는 subscriber 가 가져다쓰지 않으면 사라지는것일까? 만약 사라지지 않는다면 굉장히 곤란해질것이다.

왜냐하면, 분명 subscriber 에서는 최신의 토픽을 원할텐데 어딘가에 쌓아둔 토픽 메시지를 가져다 쓰면 발행자로부터 최신의 정보를 가져오는게 아닐것이기 때문이다.

</aside>

### 결정 할 수 있다 !


![untitle](https://file.notion.so/f/f/038dea0a-4037-4914-a9cf-daf923720d0a/69520189-7905-496f-b73d-45e6d097a382/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2023-09-20_%EC%98%A4%ED%9B%84_10.33.44.png?id=bb9540e5-8066-4a65-a339-cb547ed04eb7&table=block&spaceId=038dea0a-4037-4914-a9cf-daf923720d0a&expirationTimestamp=1698760800000&signature=SQ_NWweJrW3NKS7tT6HQUPikaKWBlZ5XD9q40WSFVKU&downloadName=%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7+2023-09-20+%EC%98%A4%ED%9B%84+10.33.44.png)


대체로 우리가 사용하는 publisher 는 인자에 queue_size 를 가지고 있다. 이게 바로, 몇개의 메시지까지 저장해둘것인지이다. 큐 사이즈가 넘어가면 오래 된 메시지부터 사라진다.



# 🤖 ROS : 한개의 노드에서 여러개 센서의 데이터를 받아 한번에 작업하려면 어떻게 해야할까 ?

<aside>
💻 **문제의식 : subscriber 의 작동방식은 callback 함수를 사용하는구조인데, 다른 callback 함수 작동중에 내가 원하는 타이밍에 또다른 callback 함수를 실행시킬 수 있는걸까 ?**

<현재구조>

1. 메인쓰레드에서 perception 노드가 넘겨준 지도를 subscriber 함.
2. perception 노드 콜백함수로 들어감.
3. perception 노드 콜백함수 안에서 motion planning 함수들과 control 함수로 motion plan 객체 를 만들어 아두이노에 넘기려고 publish 함

<재민이가 말하는 구조>

1. 메인쓰레드에서 perception 노드가 넘겨준 지도를 subscriber 함.
2. perception 노드 콜백함수로 들어감

# 인용 : gps 용 큐를 만들어서 계속 받고

—— 우리가 논의 한 재민이 의견의 난관 : 현재는 perception 노드 콜백함수 내부임. 여기서 어떻게 gps subscriber 를 할거냐 ?
subscriber 는 원하는 타이밍에 가져다 쓰는게 아니라 주면 콜백함수로 받아서 사용하는것이기 때문 . ——

## 이게 콜백으로 받는 구조가 아닐 수 있음 ? == 혹시 콜백함수로 받지 않고 섭스크라이버 데이터를 사용할수있는지를 물어본거임.

1. motion planning 함수 motion plan 객체 gps 데이터를 control 함수의 인자로 사용해 motion plan 객체를 만들어 아두이노로 넘긴다

<현재구조>

1. 메인쓰레드에서 perception 노드가 넘겨준 지도를 subscriber 함.
2. perception 노드 콜백함수로 들어감.
3. perception 노드 콜백함수 안에서 motion planning 함수들과 control 함수로 motion plan 객체 를 만들어 아두이노에 넘기려고 publish 함

<재민이가 말하는 구조>

1. 메인쓰레드에서 perception 노드가 넘겨준 지도를 subscriber 함.
2. perception 노드 콜백함수로 들어감

`인용 : gps 용 큐를 만들어서 계속 받고`

—— 우리가 논의 한 재민이 의견의 난관 : 현재는 perception 노드 콜백함수 내부임. 여기서 어떻게 gps subscriber 를 할거냐 ?
subscriber 는 원하는 타이밍에 가져다 쓰는게 아니라 주면 콜백함수로 받아서 사용하는것이기 때문 . ——

`이게 콜백으로 받는 구조가 아닐 수 있음 ? == 혹시 콜백함수로 받지 않고 섭스크라이버 데이터를 사용할수있는지를 물어본거임.`

1. motion planning 함수 motion plan 객체 gps 데이터를 control 함수의 인자로 사용해 motion plan 객체를 만들어 아두이노로 넘긴다
</aside>

### 결론 : 여러개의 센서에서 발행 한 토픽 메시지를 한개 노드에 가져와서 사용 가능하다 !

```python
#!/usr/bin/env python

import rospy
from sensor_msgs.msg import NavSatFix, LaserScan
from custom_msgs.msg import CombinedData  # Custom message type for combined data

def gps_callback(data):
    # GPS 데이터 수신 콜백 함수
    global gps_data
    gps_data = data

def lidar_callback(data):
    # LiDAR 데이터 수신 콜백 함수
    global lidar_data
    lidar_data = data

def combine_and_publish_data():
    # ROS 노드 초기화
    rospy.init_node('combine_data_node', anonymous=True)

    # GPS Subscriber 생성
    rospy.Subscriber('gps_topic', NavSatFix, gps_callback)

    # LiDAR Subscriber 생성
    rospy.Subscriber('lidar_topic', LaserScan, lidar_callback)

    # CombinedData 메시지를 발행할 Publisher 생성
    combined_data_publisher = rospy.Publisher('combined_data_topic', CombinedData, queue_size=10)

    # 루프에서 결합된 데이터 발행
    rate = rospy.Rate(10)  # 발행 속도 (10 Hz로 설정)
    while not rospy.is_shutdown():
        # GPS 데이터와 LiDAR 데이터를 결합하여 CombinedData 메시지 생성
        combined_msg = CombinedData()
        combined_msg.gps_data = gps_data
        combined_msg.lidar_data = lidar_data

        # CombinedData 메시지를 발행
        combined_data_publisher.publish(combined_msg)

        rate.sleep()

if __name__ == '__main__':
    gps_data = None
    lidar_data = None
    try:
        combine_and_publish_data()
    except rospy.ROSInterruptException:
        pass
```