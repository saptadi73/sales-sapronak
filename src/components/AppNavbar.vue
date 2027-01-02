<script setup lang="ts">
import { computed, ref } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { useSessionStore } from '@/stores/session'

const route = useRoute()
const router = useRouter()
const sessionStore = useSessionStore()

const mobileOpen = ref(false)

const links = computed(() => [
  { label: 'QR Generator', to: '/qr-generator' },
  { label: 'QR Reader', to: '/qr-reader' },
  { label: 'Sales Order', to: '/sales-order' },
  { label: 'Sales Orders', to: '/sales-orders' },
  { label: 'Ganti Password', to: '/change-password' },
])

async function logout() {
  sessionStore.logout()
  mobileOpen.value = false
  await router.push('/login')
}

function closeMobile() {
  mobileOpen.value = false
}
</script>

<template>
  <header class="sticky top-0 z-40 border-b border-slate-200 bg-white/95 backdrop-blur">
    <div class="mx-auto flex max-w-7xl items-center justify-between px-4 py-3 sm:px-6">
      <RouterLink
        to="/qr-generator"
        class="flex items-center gap-2 text-base font-bold text-slate-800"
        @click="closeMobile"
      >
        <img src="/logo-sapro.png" alt="Logo Sapronak" class="h-9 w-9 rounded-lg object-cover" />
        <span>Sales Sapronak</span>
      </RouterLink>

      <button
        type="button"
        class="inline-flex min-h-10 items-center gap-2 rounded-lg border border-slate-300 px-3 py-2 text-sm font-semibold text-slate-700 transition hover:bg-slate-50 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-emerald-600 lg:hidden"
        :aria-expanded="mobileOpen"
        aria-controls="mobile-navigation"
        :aria-label="mobileOpen ? 'Tutup menu navigasi' : 'Buka menu navigasi'"
        @click="mobileOpen = !mobileOpen"
      >
        <svg v-if="!mobileOpen" aria-hidden="true" viewBox="0 0 20 20" fill="none" class="h-5 w-5">
          <path
            d="M3 5h14M3 10h14M3 15h14"
            stroke="currentColor"
            stroke-width="1.7"
            stroke-linecap="round"
          />
        </svg>
        <svg v-else aria-hidden="true" viewBox="0 0 20 20" fill="none" class="h-5 w-5">
          <path
            d="m5 5 10 10M15 5 5 15"
            stroke="currentColor"
            stroke-width="1.7"
            stroke-linecap="round"
          />
        </svg>
        {{ mobileOpen ? 'Tutup' : 'Menu' }}
      </button>

      <nav class="hidden items-center gap-2 lg:flex">
        <RouterLink
          v-for="item in links"
          :key="item.to"
          :to="item.to"
          class="rounded-lg px-3 py-2 text-sm font-medium"
          :class="
            route.path === item.to
              ? 'bg-slate-900 text-white'
              : 'text-slate-600 hover:bg-slate-100 hover:text-slate-900'
          "
        >
          {{ item.label }}
        </RouterLink>
        <button
          type="button"
          class="rounded-lg bg-rose-600 px-3 py-2 text-sm font-medium text-white hover:bg-rose-700"
          @click="logout"
        >
          Logout
        </button>
      </nav>
    </div>

    <nav
      v-if="mobileOpen"
      id="mobile-navigation"
      class="space-y-2 border-t border-slate-200 bg-slate-50/80 px-4 py-3 lg:hidden"
      aria-label="Navigasi utama"
    >
      <RouterLink
        v-for="item in links"
        :key="item.to"
        :to="item.to"
        class="block min-h-10 rounded-lg px-3 py-2 text-sm font-medium"
        :class="
          route.path === item.to
            ? 'bg-slate-900 text-white'
            : 'text-slate-600 hover:bg-slate-100 hover:text-slate-900'
        "
        @click="closeMobile"
      >
        {{ item.label }}
      </RouterLink>
      <button
        type="button"
        class="min-h-10 w-full rounded-lg bg-rose-600 px-3 py-2 text-sm font-medium text-white hover:bg-rose-700"
        @click="logout"
      >
        Logout
      </button>
    </nav>
  </header>
</template>
