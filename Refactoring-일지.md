## 23.05.04 - 유저가 참여하고 있는 일정 리스트 반환 형식 수정
### 요약
유저가 참여하고 있는 일정 리스트에서 해당 일정에 참여하는 유저도 알 수 있도록 `participants`(참여하고 있는 유저의 이름 리스트) 인스턴스 변수 추가
<details>
<summary>반환 형식 수정 전&후</summary>

* 수정 전
```
[  
  {
    "dateTuneState": true,
    "meetingNo": 0,
    "no": 0,
    "placeTuneState": true,
    "scheduleName": "string"
  }
]
```
* 수정 후
```
[
  {
    "dateTuneState": true,
    "meetingNo": 0,
    "no": 0,
    "participants": [
      "string"
    ],
    "placeTuneState": true,
    "scheduleName": "string"
  }
]
```
</details>

### 이슈 수행 이유
1. 클라인트측에서 필요한 정보(유저가 참여하고 있는 일정에 대해 보여줄 수 있는 정보가 부족하기 때문)

### 로직
컨트롤러에서 해당 요청을 받으면 아래와 같은 로직 수행
1. attendance(참여) 테이블에서 해당 유저가 참여하고 있는 모든 일정 조회
2. scheduleService에서 getUserNameListBySchedule() 메서드로 해당 일정에 참여하고 있는 모든 유저 조회
* UserService.java
```java
    @Transactional
    public List<ScheduleResponseDto> getScheduleList(SessionUser sessionUser) {
        return attendanceRepository.findAttendanceByUser(userRepository.getById(sessionUser.getUserNo())).stream() // 참여하는 모든 일정 조회
                .map(p -> new ScheduleResponseDto(
                                p.getSchedule(),
                                scheduleService.getUserNameListBySchedule(p.getSchedule()) // 해당 일정에 참여하는 모든 유저 조회
                        )
                )
                .collect(Collectors.toList());
    }
```
* ScheduleService.java
```java
    // 일정에 참여하는 유저 조회
    public List<String> getUserNameListBySchedule(Schedule schedule) {
        return attendanceRepository.findAttendanceBySchedule(schedule).stream()
                .map(p -> p.getUser().getName())
                .collect(Collectors.toList());
    }
```

### 문제점
<details>
<summary>테스트 시 반환되는 데이터</summary>

```
[
    {
        dateTuneState: true,
        meetingNo: 1,
        no: 1,
        participants: ['김유정'],
        placeTuneState: false,
        scheduleName: "테스트 일정"
    },
    {
        dateTuneState: true,
        meetingNo: 1,
        no: 2,
        participants:  ['김유정', '김유미', '김민섭'],
        placeTuneState: false,
        scheduleName: "저녁 식사",
    },
    {
        dateTuneState: true,
        meetingNo: 1,
        no: 3,
        participants:  ['김유정', '김유미', '김민섭'],
        placeTuneState: false,
        scheduleName: "점심 식사",
    },
    {
        dateTuneState: true,
        meetingNo: 1,
        no: 4,
        participants:  ['김유정', '김유미'],
        placeTuneState: false,
        scheduleName: "월미도",
    },
    {
        dateTuneState: true,
        meetingNo: null,
        no: 5,
        participants: ['김유정'],
        placeTuneState: false,
        scheduleName: "4월30일 ,도서관"
    }
]
```

</details>

예상 쿼리 횟수: 1 + 1 + n = 1 + 1 + 5 = 6
* 1: 세션의 유저 정보로 유저 찾기
* 1: attendance에서 유저가 속한 모든 일정 조회
* n: 유저가 속한 일정 갯수, 일정별로 attendance에서 해당 일정에 속한 유저 조회
실제 쿼리 횟수: 1 + 1 + n + n + (m - 1) = 1 + 1 + 5 + 5 + 2 = 14
* 1: 세션의 유저 정보로 유저 찾기
* 1: attendance에서 유저가 속한 모든 일정 조회
* n: 일정 조회(attendance와 연관관계에 있는 일정에 접근하여 해당 일정을 조회하는 쿼리 발생. n + 1문제)
* n: 유저가 속한 일정 갯수, 일정별로 attendance에서 해당 일정에 속한 유저 조회

AttendanceRepository에 두번 접근(유저가 참여하는 일정 리스트 조회, 일정에 참여하는 유저 리스트 조회)하게 되면서 아래와 같이 쿼리 발생
```
Hibernate: 
    select // <- 해당 유저가 참여하고 있는 모든 유저 조회
        attendance0_.attendance_no as attendan1_0_,
        attendance0_.schedule_no as schedule2_0_,
        attendance0_.user_no as user_no3_0_ 
    from
        attendance attendance0_ 
    where
        attendance0_.user_no=?
Hibernate: 
    select // <- 유저가 참여하고 있는 일정에 참여하는 모든 유저 조회
        attendance0_.attendance_no as attendan1_0_,
        attendance0_.schedule_no as schedule2_0_,
        attendance0_.user_no as user_no3_0_ 
    from
        attendance attendance0_ 
    where
        attendance0_.schedule_no=?
Hibernate: 
    select
        user0_.user_no as user_no1_10_0_,
        user0_.email as email2_10_0_,
        user0_.name as name3_10_0_,
        user0_.profile_url as profile_4_10_0_,
        user0_.role as role5_10_0_ 
    from
        user user0_ 
    where
        user0_.user_no=?
Hibernate: 
    select
        schedule0_.schedule_no as schedule1_5_0_,
        schedule0_.date_tune_state as date_tun2_5_0_,
        schedule0_.meeting_no as meeting_6_5_0_,
        schedule0_.place_tune_state as place_tu3_5_0_,
        schedule0_.schedule_code as schedule4_5_0_,
        schedule0_.schedule_name as schedule5_5_0_ 
    from
        schedule schedule0_ 
    where
        schedule0_.schedule_no=?
Hibernate: 
    select
        attendance0_.attendance_no as attendan1_0_,
        attendance0_.schedule_no as schedule2_0_,
        attendance0_.user_no as user_no3_0_ 
    from
        attendance attendance0_ 
    where
        attendance0_.schedule_no=?
Hibernate: 
    select
        user0_.user_no as user_no1_10_0_,
        user0_.email as email2_10_0_,
        user0_.name as name3_10_0_,
        user0_.profile_url as profile_4_10_0_,
        user0_.role as role5_10_0_ 
    from
        user user0_ 
    where
        user0_.user_no=?
Hibernate: 
    select
        user0_.user_no as user_no1_10_0_,
        user0_.email as email2_10_0_,
        user0_.name as name3_10_0_,
        user0_.profile_url as profile_4_10_0_,
        user0_.role as role5_10_0_ 
    from
        user user0_ 
    where
        user0_.user_no=?
Hibernate: 
    select
        schedule0_.schedule_no as schedule1_5_0_,
        schedule0_.date_tune_state as date_tun2_5_0_,
        schedule0_.meeting_no as meeting_6_5_0_,
        schedule0_.place_tune_state as place_tu3_5_0_,
        schedule0_.schedule_code as schedule4_5_0_,
        schedule0_.schedule_name as schedule5_5_0_ 
    from
        schedule schedule0_ 
    where
        schedule0_.schedule_no=?
Hibernate: 
    select
        attendance0_.attendance_no as attendan1_0_,
        attendance0_.schedule_no as schedule2_0_,
        attendance0_.user_no as user_no3_0_ 
    from
        attendance attendance0_ 
    where
        attendance0_.schedule_no=?
Hibernate: 
    select
        schedule0_.schedule_no as schedule1_5_0_,
        schedule0_.date_tune_state as date_tun2_5_0_,
        schedule0_.meeting_no as meeting_6_5_0_,
        schedule0_.place_tune_state as place_tu3_5_0_,
        schedule0_.schedule_code as schedule4_5_0_,
        schedule0_.schedule_name as schedule5_5_0_ 
    from
        schedule schedule0_ 
    where
        schedule0_.schedule_no=?
Hibernate: 
    select
        attendance0_.attendance_no as attendan1_0_,
        attendance0_.schedule_no as schedule2_0_,
        attendance0_.user_no as user_no3_0_ 
    from
        attendance attendance0_ 
    where
        attendance0_.schedule_no=?
Hibernate: 
    select
        schedule0_.schedule_no as schedule1_5_0_,
        schedule0_.date_tune_state as date_tun2_5_0_,
        schedule0_.meeting_no as meeting_6_5_0_,
        schedule0_.place_tune_state as place_tu3_5_0_,
        schedule0_.schedule_code as schedule4_5_0_,
        schedule0_.schedule_name as schedule5_5_0_ 
    from
        schedule schedule0_ 
    where
        schedule0_.schedule_no=?
Hibernate: 
    select
        attendance0_.attendance_no as attendan1_0_,
        attendance0_.schedule_no as schedule2_0_,
        attendance0_.user_no as user_no3_0_ 
    from
        attendance attendance0_ 
    where
        attendance0_.schedule_no=?
Hibernate: 
    select
        schedule0_.schedule_no as schedule1_5_0_,
        schedule0_.date_tune_state as date_tun2_5_0_,
        schedule0_.meeting_no as meeting_6_5_0_,
        schedule0_.place_tune_state as place_tu3_5_0_,
        schedule0_.schedule_code as schedule4_5_0_,
        schedule0_.schedule_name as schedule5_5_0_ 
    from
        schedule schedule0_ 
    where
        schedule0_.schedule_no=?

```
