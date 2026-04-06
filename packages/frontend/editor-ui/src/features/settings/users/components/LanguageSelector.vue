<template>
	<div class="language-selector">
		<n8n-select
			v-model="selectedLocale"
			:placeholder="i18n.baseText('settings.language.select')"
			@update:model-value="handleLanguageChange"
			class="language-select"
		>
			<n8n-option
				v-for="locale in availableLocales"
				:key="locale.value"
				:value="locale.value"
				:label="locale.label"
			/>
		</n8n-select>
	</div>
</template>

<script lang="ts" setup>
import { ref, onMounted } from 'vue';
import { useI18n } from '@n8n/i18n';
import { setLanguage } from '@n8n/i18n';
import { useUsersStore } from '@/features/settings/users/users.store';
import { ElMessage } from 'element-plus';

const i18n = useI18n();
const usersStore = useUsersStore();

const selectedLocale = ref<string>('zh');

const availableLocales = [
	{ value: 'en', label: 'English' },
	{ value: 'zh', label: '中文' },
];

const handleLanguageChange = async (locale: string) => {
	try {
		// Update language in i18n
		setLanguage(locale);

		// Save to user settings
		await usersStore.updateUserSettings({ locale });

		// Show success message
		const messageKey = locale === 'zh' ? 'settings.language.changed' : 'settings.language.changed';
		ElMessage.success(i18n.baseText(messageKey));

		// Reload page to apply language changes fully
		window.location.reload();
	} catch (error) {
		console.error('Failed to update language:', error);
		ElMessage.error(i18n.baseText('generic.error'));
		// Revert selection on error
		selectedLocale.value = i18n.locale;
	}
};

onMounted(() => {
	// Initialize with current locale from user settings or i18n
	const currentUser = usersStore.currentUser;
	if (currentUser?.settings?.locale) {
		selectedLocale.value = currentUser.settings.locale;
	} else {
		selectedLocale.value = i18n.locale;
	}
});
</script>

<style scoped lang="scss">
.language-selector {
	display: flex;
	align-items: center;
	gap: var(--spacing-xs);
}

.language-select {
	min-width: 150px;
}
</style>
