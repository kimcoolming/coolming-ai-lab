<script setup>
import { aiLabPosts } from "@/data/aiLabPosts";

const latestPosts = aiLabPosts.slice(0, 3);

const getInitial = (title) => {
  return title.charAt(0).toUpperCase();
};

const techStack = ["Independent", "AI-Powered", "Global"];
</script>

<template>
  <div class="home-page">
    <section class="home-hero">
      <div class="home-hero__grid"></div>
      <div class="home-hero__glow home-hero__glow--one"></div>
      <div class="home-hero__glow home-hero__glow--two"></div>

      <div class="home-hero__inner">
        <div class="home-hero__badge">
          <span class="home-hero__badge-dot"></span>
          Independent App Studio
        </div>

        <h1 class="home-hero__title">
          Small Apps.<br />
          <span class="home-hero__title--gradient">Real Solutions.</span>
        </h1>

        <p class="home-hero__desc">
          Coolming AI Studio은 일상의 불편함을 해결하는 디지털 제품을 연구하고 개발하는 독립 앱 스튜디오입니다.
        </p>

        <div class="home-hero__actions">
          <v-btn to="/templates" color="primary" size="x-large" rounded="pill" variant="flat"> Explore Apps </v-btn>

          <v-btn to="/services" size="x-large" rounded="pill" variant="outlined" class="home-hero__outline-btn">
            About Studio
          </v-btn>
        </div>

        <div class="home-hero__chips">
          <v-chip v-for="tech in techStack" :key="tech" size="small" variant="outlined" class="home-hero__chip">
            {{ tech }}
          </v-chip>
        </div>

        <div class="home-hero__stats">
          <div class="hero-stat-card">
            <div class="hero-stat-card__icon">
              <v-icon size="18">mdi-flask-outline</v-icon>
            </div>
            <div class="hero-stat-card__label">Studio</div>
            <div class="hero-stat-card__value">Coolming AI Studio</div>
            <div class="hero-stat-card__sub">독립 앱 개발 스튜디오</div>
          </div>

          <div class="hero-stat-card">
            <div class="hero-stat-card__icon">
              <v-icon size="18">mdi-layers-outline</v-icon>
            </div>
            <div class="hero-stat-card__label">Products</div>
            <div class="hero-stat-card__value">Everyday Apps</div>
            <div class="hero-stat-card__sub">생활 속 문제 해결</div>
          </div>

          <div class="hero-stat-card">
            <div class="hero-stat-card__icon">
              <v-icon size="18">mdi-rocket-launch-outline</v-icon>
            </div>
            <div class="hero-stat-card__label">Focus</div>
            <div class="hero-stat-card__value">Global</div>
            <div class="hero-stat-card__sub">국경 없는 디지털 제품</div>
          </div>
        </div>
      </div>
    </section>

    <section class="home-section">
      <div class="section-title">Latest from the Lab</div>

      <v-row>
        <v-col v-for="post in latestPosts" :key="post.id" cols="12" md="4">
          <v-card class="ai-card latest-card" :to="`/ai-lab/${post.id}`" rounded="xl">
            <v-card-item>
              <template #prepend>
                <v-avatar color="primary" size="44" class="latest-card__avatar">
                  {{ getInitial(post.title) }}
                </v-avatar>
              </template>

              <v-card-title>
                {{ post.title }}
              </v-card-title>

              <v-card-subtitle>
                {{ post.date }}
              </v-card-subtitle>
            </v-card-item>

            <v-card-text class="latest-card__summary">
              {{ post.summary }}
            </v-card-text>

            <v-card-actions>
              <v-btn :to="`/ai-lab/${post.id}`" variant="text" color="primary"> Read Article </v-btn>
            </v-card-actions>
          </v-card>
        </v-col>
      </v-row>
    </section>

    <section class="home-section">
      <div class="section-title">Explore</div>

      <v-row>
        <v-col cols="12" md="4">
          <v-card class="feature-card" to="/ai-lab" rounded="xl">
            <v-card-item>
              <template #prepend>
                <div class="feature-card__icon">
                  <v-icon size="28">mdi-flask-outline</v-icon>
                </div>
              </template>

              <v-card-title>Lab</v-card-title>
            </v-card-item>

            <v-card-text> AI 실험과 바이브코딩 기록을 차근차근 정리하는 공간 </v-card-text>
          </v-card>
        </v-col>

        <v-col cols="12" md="4">
          <v-card class="feature-card" to="/templates" rounded="xl">
            <v-card-item>
              <template #prepend>
                <div class="feature-card__icon">
                  <v-icon size="28">mdi-view-grid-outline</v-icon>
                </div>
              </template>

              <v-card-title>Apps</v-card-title>
            </v-card-item>

            <v-card-text> 일상을 위한 디지털 제품과 출시 소식 </v-card-text>
          </v-card>
        </v-col>

        <v-col cols="12" md="4">
          <v-card class="feature-card" to="/services" rounded="xl">
            <v-card-item>
              <template #prepend>
                <div class="feature-card__icon">
                  <v-icon size="28">mdi-robot-outline</v-icon>
                </div>
              </template>

              <v-card-title>Studio</v-card-title>
            </v-card-item>

            <v-card-text> 스튜디오의 방향과 제품 개발 원칙 </v-card-text>
          </v-card>
        </v-col>
      </v-row>
    </section>
  </div>
</template>
