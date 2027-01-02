<script setup lang="ts">
import { reactive, ref } from 'vue'
import { useRouter } from 'vue-router'
import { changePassword } from '@/services/odooApi'
import { useSessionStore } from '@/stores/session'

const router = useRouter()
const sessionStore = useSessionStore()
const loading = ref(false)
const errorMessage = ref('')

const form = reactive({
  currentPassword: '',
  newPassword: '',
  confirmPassword: '',
})

async function submitChangePassword() {
  errorMessage.value = ''

  if (!sessionStore.user?.uid || !sessionStore.user.login) {
    errorMessage.value = 'Session user tidak lengkap. Silakan login ulang.'
    return
  }

  if (form.newPassword.length < 8) {
    errorMessage.value = 'Password baru minimal 8 karakter.'
    return
  }

  if (form.newPassword !== form.confirmPassword) {
    errorMessage.value = 'Konfirmasi password baru tidak sama.'
    return
  }

  loading.value = true
  try {
    await changePassword({
      userId: sessionStore.user.uid,
      login: sessionStore.user.login,
      currentPassword: form.currentPassword,
      newPassword: form.newPassword,
    })

    sessionStore.logout()
    await router.push({
      path: '/login',
      query: { message: 'Password berhasil diubah. Silakan login dengan password baru.' },
    })
  } catch (error) {
    errorMessage.value = error instanceof Error ? error.message : 'Password gagal diubah.'
  } finally {
    loading.value = false
  }
}
</script>

<template>
  <section class="mx-auto w-full max-w-xl rounded-2xl border border-slate-200 bg-white p-5 shadow-sm sm:p-7">
    <div class="flex items-center gap-3">
      <img src="/logo-sapro.png" alt="Logo Sapronak" class="h-12 w-12 rounded-xl object-cover" />
      <div>
        <h1 class="text-2xl font-bold text-slate-900">Ganti Password</h1>
        <p class="mt-1 text-sm text-slate-600">Perbarui password akun Odoo Anda.</p>
      </div>
    </div>

    <form class="mt-6 space-y-4" @submit.prevent="submitChangePassword">
      <label class="block space-y-1">
        <span class="text-sm font-medium text-slate-700">Password saat ini</span>
        <input
          v-model="form.currentPassword"
          type="password"
          required
          autocomplete="current-password"
          class="min-h-11 w-full rounded-lg border border-slate-300 px-3 py-2 text-sm outline-none ring-emerald-500 focus:ring"
        />
      </label>

      <label class="block space-y-1">
        <span class="text-sm font-medium text-slate-700">Password baru</span>
        <input
          v-model="form.newPassword"
          type="password"
          required
          minlength="8"
          autocomplete="new-password"
          class="min-h-11 w-full rounded-lg border border-slate-300 px-3 py-2 text-sm outline-none ring-emerald-500 focus:ring"
        />
      </label>

      <label class="block space-y-1">
        <span class="text-sm font-medium text-slate-700">Konfirmasi password baru</span>
        <input
          v-model="form.confirmPassword"
          type="password"
          required
          minlength="8"
          autocomplete="new-password"
          class="min-h-11 w-full rounded-lg border border-slate-300 px-3 py-2 text-sm outline-none ring-emerald-500 focus:ring"
        />
      </label>

      <p class="text-xs text-slate-500">Minimal 8 karakter. Setelah berhasil, Anda akan diminta login kembali.</p>
      <p v-if="errorMessage" class="text-sm text-rose-600">{{ errorMessage }}</p>

      <button
        type="submit"
        :disabled="loading"
        class="min-h-11 w-full rounded-lg bg-emerald-600 px-4 py-2.5 text-sm font-semibold text-white hover:bg-emerald-700 disabled:cursor-not-allowed disabled:bg-emerald-300"
      >
        {{ loading ? 'Menyimpan...' : 'Simpan Password Baru' }}
      </button>
    </form>
  </section>
</template>
