main() 시작 시 start_view를 시작한다.

플레이어 수와 말의 개수를 입력 받고 play버튼을 누른다 

play 버튼이 눌러졌을 때 플레이어 수와 말의 수 중 하나라도 null값이면 error message를 출력한다.

- start view에서 입력받고 controller에서 model의 set_num_player(),set_num_marker()를 통해 start_model의 num_player, num_marker에 저장한다.

controller의 make_yut을 통해 yut을 4개 생성하고 list_yut (<- yut 배열)에 넣는다.
이 때 처음 생성되는 yut은 back_do를 true로 한다.

list_yut을 main_viewr에게 준다.

controller의 get_num_player()와 get_num_marker()를 통해 start_model의 num_player, num_marker를 불러오고 main_viewr에게 전해준다.

controller는 main_viewr를 실행한다.

throw버튼을 누른다

controller에서 model의 set_yut()을 실행한다.

앞과 뒤를 결정 짓는 값을 랜덤으로 가져온다.

가져온 값을 yut의 front_back에 준다.

controller에서 model의 cal_yut()을 실행한다.

나온 yut의 값에 맞게 도, 개, 걸, 윷, 모, 백도 를 정하고 model의 go_mark에 저장한다.

go_mark를 controller를 통해 main_view에전달한다.

main_view는 go_mark에 맞게 윷을 굴린다.

사용자가 marker을 선택한다.

윷이 굴려지기 전에 말을 선택했다면 아무것도 하지 않는다.

controller에서 선택된 marker의 set_position()을 실행한다.

marker가 그룹화 되어있는지 확인한다.

그룹화 되어있지 않다면 position값을 나온 윷의 값만큼 더한다.

그룹화 되어있다면 그룹화된 다른 말들의 position값도 같게 만든다(이는 아래의 모든 경우에 해당한다).

position이 0이라면 marker가 보관되는곳에 있는다.

1이면 시작점 + 1의 위치에 있는다.

controller에서 model의 move_marker()를 통해 선택된 marker의 position값 만큼 움직인다.

나간 말이 없는데 백도가 나온다면 움직일 수 없다.

윷이나 모가 나왔을 경우 

내가 움직인 곳에 상대 말이 있을 경우 상대 말의 position을 0으로 만든다.

만약 상대의 말이 그룹화 되어 있다면

그룹화 된 다른 말들도 position을 0으로 만든다.

내가 움직인 곳에 자신의 말이 있을 경우 marker의 group(marker 배열)에 기존에 있던 marker를 추가한다. 

기존에 있던 marker는 보이지 않게 한다.

marker가 움직이다 갈림길을 만난다면 가장 가까운 곳으로 간다.

marker가 한 바퀴 다 돌았을 경우 goal 값에 1을 추가한다.

goal = set_num_player일 경우 해당 player를 winner에 저장한다.

controller는 end_viewr를 실행한다.

end_viewr는 승리한 사람에 winner에 맞는 player를 출력한다.

exit버튼을 누를 경우 게임을 종료한다.

restart를 누를 경우 start_viewr를 호출한다.


