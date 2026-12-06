# lovepin

Home screen widget messenger for couples. (WIP)
커플 전용 홈 화면 위젯 메신저. (개발 중)

## Features

- 초대 코드로 1:1 연결
- 텍스트 / 사진 + 캡션 전송
- 문구 템플릿, 위젯 테마
- Supabase Realtime + FCM으로 위젯 갱신 (Android)

## Stack

Flutter · Riverpod · Supabase · FCM · home_widget

## Run

```bash
flutter pub get
flutter run
```

`.env`

```
SUPABASE_URL=
SUPABASE_ANON_KEY=
```

DB: `supabase/full_setup.sql`
