회사에서 써본게 vue2 였는데, vue3가 좋다길래... 도저어어언

### Vue3 설치
1. npm 최신 릴리즈로 업데이트
2. vue 최신 버전으로 업데이트
3. vue create {project명}
  Vue3 선택하여 프로젝트 생성
4. 기본 run 해보니까 tsconfig.json 또는 jsconfig.json 없다고 워닝 주길래 파일 생성

### Vue-router 추가
1. vue-router 추가 그냥하면 안되서 @next 붙여 줘야 한단다
  npm i vue-router@next
2. src 밑에 router.js 생성
3. main.js 열어서 router 셋팅
4. App.vue 열어서 <router-view /> 셋팅

### UI framework
Vuetify랑 Quasar랑 고민하다가 Vuetify3를 써보려 했었는데, 아직 stable이 아니라 그런가 빌드하다가 Cannot find module 'fs/promises' 에러 만나서 포기하고 Quasar로 정했다.
1. vue add quasar
  처음에 기본 셋팅 여부 묻길래 Y 했다가 또 vue3랑 안맞아서 다시 밀고 N로 했다...