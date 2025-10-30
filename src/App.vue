<script setup>
import { ref, computed, watch } from 'vue'
import { useDisplay } from 'vuetify'

// Vuetifyのブレークポイント情報を取得
const { lgAndUp, mdAndDown } = useDisplay()

// 状態管理
const drawer = lgAndUp.value ? ref(true) : ref(false)
const submenu = ref(false)

// メソッド
function toggleSubmenu() {
  submenu.value = !submenu.value
}

// メインドロワーが閉じられた時にサブメニューも閉じる
watch(drawer, (newValue) => {
  if (!newValue && submenu.value) {
    submenu.value = false
  }
})

// サブメニューの動的スタイル
const submenuStyle = computed(() => ({
  left: drawer.value ? '238px' : '0',
  zIndex: mdAndDown.value ? 1007 : 1004
}))

// App Barの動的スタイル
const appbarStyle = computed(() => ({
  zIndex: mdAndDown.value ? 1006 : 'auto'
}))
</script>

<template>
  <v-app>
    <!-- メインDrawer -->
    <v-navigation-drawer 
      v-model="drawer" 
      :width="238"
    >
      <v-list>
        <v-list-item title="ホーム" prepend-icon="mdi-home"></v-list-item>
        <v-list-item title="設定" prepend-icon="mdi-cog" @click="toggleSubmenu"></v-list-item>
      </v-list>
    </v-navigation-drawer>

    <!-- サブメニュー（v-navigation-drawerで実装） -->
    <v-navigation-drawer 
      v-model="submenu" 
      location="left"
      :style="submenuStyle"
      temporary
      :width="240"
    >
      <v-list>
        <v-list-item title="プロフィール" prepend-icon="mdi-account"></v-list-item>
        <v-list-item title="セキュリティ" prepend-icon="mdi-lock"></v-list-item>
        <v-list-item title="通知" prepend-icon="mdi-bell"></v-list-item>
      </v-list>
    </v-navigation-drawer>

    <!-- md以下のときだけ表示する App Bar -->
    <v-app-bar 
      v-if="mdAndDown" 
      :style="appbarStyle"
      app 
      dark
      >
      <v-app-bar-nav-icon @click="drawer = !drawer"></v-app-bar-nav-icon>
      <v-toolbar-title>サブメニュー下のApp Bar</v-toolbar-title>
    </v-app-bar>

    <!-- メインコンテンツ -->
    <v-main>
      <v-container class="border">
        <p>v-containerで囲った</p>
        <p>メインコンテンツ領域</p>
      </v-container>
    </v-main>
  </v-app>
</template>

<style>
body {
  margin: 0;
}
</style>
