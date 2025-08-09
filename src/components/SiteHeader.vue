<template>
  <header class="header">
    <a class="header__logo logo" href="#">
    </a>
    <button class="header__toggle" :class="isOpen ? 'header__toggle--open' : ''" @click="openNavigation"
      type="button"></button>
    <nav class="nav">
      <ul class="nav__list" :class="isOpen ? '' : 'nav__list--closed'">
        <li class="nav__item" v-for="(i, index) in links" :key="index">
          <a class="nav__link" :href="i.href"> {{ i.title }}</a>
        </li>
      </ul>
    </nav>
  </header>
</template>

<script setup>
import { ref } from "vue";
const links = [
  {
    title: "Главная",
    href: "#about-me",
  },
  {
    title: "Прочитанное",
    href: "#projects",
  },
  {
    title: "Хочу прочитать",
    href: "#about-me",
  },
  {
    title: "Любимое",
    href: "#about-me",
  }
];

const isOpen = ref(false);

const openNavigation = () => {
  isOpen.value = !isOpen.value;
}
</script>

<style lang="scss">
.logo {
  width: 80px;
  mask-image: url('../assets/images/logo.svg');
  mask-repeat: no-repeat;
  mask-position: center;
  mask-size: 80px;
  background-color: $secondary-bg-color;

  @media (min-width: $desktop) {
    width: 100px;
  }
}
</style>

<style lang="scss" scoped>
.header {
  padding: 10px;
  display: grid;
  grid-template-columns: 1fr 2fr;
  align-items: center;
  position: relative;
  background-color: $primary-bg-color;
}

.header__logo {
  padding: 20px;
  margin-left: 20px;

  @media (min-width: $desktop) {
    margin-left: 50px;
    justify-self: start;
  }
}

.nav{
  @media (min-width: $tablet) {
    justify-self: flex-end;
  }
}

.nav__list {
  @include base-list;
  position: absolute;
  top: 50px;
  z-index: 1;
  width: 100%;
  display: flex;
  flex-direction: column;
  background-color: $primary-bg-color;

  @media (min-width: $tablet) {
    position: unset;
    flex-direction: row;
    background-color: transparent;
    border-top: none;
  }
}

.nav__list--closed {
  display: none;

  @media (min-width: $tablet) {
    display: flex;
  }
}


.nav__item {

  @media (min-width: $tablet) {
    border: none;
  }
}

.nav__link {
  @include base-link($secondary-bg-color);
  font-family: $primary-font;
  display: block;
  padding: 20px;
  font-size: 20px;
  line-height: 21px;
  text-align: center;

  @media (min-width: $tablet) {
    gap: 20px;
    font-weight: 400;
    text-decoration-line: underline;
    text-decoration-thickness: 3px;
    text-underline-offset: 20px;
    text-decoration-color: transparent;
    transition: all 0.5s ease-in;
  }
}

.nav__link:hover {

  @media (min-width: $tablet) {}
}

.header__toggle {
  display: block;
  width: 30px;
  height: 30px;
  margin-inline: auto 20px;
  mask-image: url('../assets/icons/icon-open.svg');
  background-color: $secondary-bg-color;
  mask-repeat: no-repeat;
  mask-position: center;
  border-radius: 0;
  border: 0;
  transition: transform 0.5s ease;

  &--open {
    mask-image: url('../assets/icons/nav-close.svg');
    transform: rotate(90deg);
  }

  @media (min-width: $tablet) {
    display: none;
  }
}
</style>