<template>
  <div class="page-services">
    <div class="page-header">
      <h1 class="page-title">Studio</h1>
      <p class="page-desc">Independent App Studio</p>
    </div>
    <v-card class="ai-card mb-6" rounded="xl">
      <v-card-title>Small Apps. Real Solutions.</v-card-title>
      <v-card-text>Coolming AI Studio은 일상의 불편함을 발견하고 실용적인 디지털 제품으로 해결하는 1인 앱 개발 스튜디오입니다. AI와 웹 기술을 활용해 누구나 쉽게 사용할 수 있는 서비스를 연구합니다.</v-card-text>
    </v-card>
    <v-row>
      <v-col v-for="item in [
        { title: 'Discover', desc: '실제 사용자 문제와 수요를 먼저 확인합니다.' },
        { title: 'Build', desc: '작고 실용적인 제품을 설계하고 개발합니다.' },
        { title: 'Improve', desc: '사용자 반응을 바탕으로 지속적으로 개선합니다.' }
      ]" :key="item.title" cols="12" md="4">
        <v-card class="ai-card h-100" rounded="xl">
          <v-card-title>{{ item.title }}</v-card-title>
          <v-card-text>{{ item.desc }}</v-card-text>
        </v-card>
      </v-col>
    </v-row>
  </div>
</template>
