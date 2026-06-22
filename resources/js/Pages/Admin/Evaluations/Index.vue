<script setup>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import { Head, Link, router } from '@inertiajs/vue3';
import { ref, watch } from 'vue';
import debounce from 'lodash/debounce';
import Pagination from '@/Components/Pagination.vue'; // assuming it exists or I can use simple links

const props = defineProps({
    evaluations: Object,
    filters: Object,
});

const search = ref(props.filters?.search ?? '');
const status = ref(props.filters?.status ?? '');

watch([search, status], debounce(() => {
    router.get(route('admin.evaluations.index'), {
        search: search.value,
        status: status.value
    }, { preserveState: true, preserveScroll: true, replace: true });
}, 300));

function togglePublish(id) {
    router.post(route('admin.evaluations.publish', id), {}, { preserveScroll: true });
}

function deleteEvaluation(id) {
    if (confirm('Voulez-vous vraiment supprimer cette évaluation ?')) {
        router.delete(route('admin.evaluations.destroy', id));
    }
}
</script>

<template>
    <Head title="Évaluations" />
    <AuthenticatedLayout>
        <template #header>
            <div class="flex flex-col sm:flex-row sm:justify-between sm:items-center gap-4">
                <div>
                    <h2 class="text-xl font-bold text-slate-900 tracking-tight">Évaluations</h2>
                    <p class="text-xs text-slate-500 font-medium">Gérez et concevez des examens chronométrés pour vos classes.</p>
                </div>
                <Link :href="route('admin.evaluations.create')"
                    class="bg-slate-900 text-white px-5 py-2.5 rounded-xl hover:bg-slate-800 font-bold text-sm shadow-xl shadow-slate-200/50 transition-all hover:-translate-y-0.5 active:translate-y-0 flex items-center justify-center gap-2 w-fit">
                    <svg class="size-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.5"><path stroke-linecap="round" stroke-linejoin="round" d="M12 4v16m8-8H4"/></svg>
                    Nouvelle évaluation
                </Link>
            </div>
        </template>

        <div class="py-6 animate-reveal">
            <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 space-y-6">
                <!-- Filters -->
                <div class="flex flex-col sm:flex-row gap-4 items-center justify-between bg-white p-4 rounded-2xl border border-slate-100 shadow-sm">
                    <div class="relative w-full sm:w-96">
                        <div class="absolute inset-y-0 left-0 pl-3 flex items-center pointer-events-none">
                            <svg class="size-4 text-slate-400" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
                            </svg>
                        </div>
                        <input v-model="search" type="text" placeholder="Rechercher par titre, matière, classe..."
                            class="pl-10 w-full rounded-xl border-slate-200 text-sm focus:ring-indigo-500 focus:border-indigo-500 bg-slate-50 focus:bg-white transition-colors" />
                    </div>
                    
                    <div class="flex items-center gap-2 w-full sm:w-auto">
                        <select v-model="status" class="w-full sm:w-auto rounded-xl border-slate-200 text-sm focus:ring-indigo-500 focus:border-indigo-500 bg-slate-50 focus:bg-white cursor-pointer">
                            <option value="">Tous les statuts</option>
                            <option value="published">Publiées</option>
                            <option value="draft">Brouillons</option>
                        </select>
                    </div>
                </div>

                <!-- Table -->
                <div class="bg-white rounded-2xl border border-slate-100 shadow-sm overflow-hidden">
                    <div class="overflow-x-auto">
                        <table class="w-full text-sm border-collapse">
                            <thead>
                                <tr class="bg-slate-50/80 text-slate-500 text-[11px] uppercase tracking-wider font-bold">
                                    <th class="px-6 py-4 text-left border-b border-slate-100 w-1/3">Évaluation</th>
                                    <th class="px-6 py-4 text-left border-b border-slate-100">Classe</th>
                                    <th class="px-6 py-4 text-center border-b border-slate-100">Détails</th>
                                    <th class="px-6 py-4 text-center border-b border-slate-100">Statut</th>
                                    <th class="px-6 py-4 text-right border-b border-slate-100">Actions</th>
                                </tr>
                            </thead>
                            <tbody class="divide-y divide-slate-100">
                                <tr v-if="evaluations.data.length === 0">
                                    <td colspan="5" class="px-8 py-24 text-center">
                                        <div class="flex flex-col items-center justify-center">
                                            <div class="size-12 rounded-full bg-slate-50 flex items-center justify-center mb-3 border border-slate-100">
                                                <svg class="size-6 text-slate-300" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.5">
                                                    <path stroke-linecap="round" stroke-linejoin="round" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 002-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10" />
                                                </svg>
                                            </div>
                                            <p class="text-slate-400 font-medium text-sm">Aucune évaluation trouvée</p>
                                        </div>
                                    </td>
                                </tr>
                                <tr v-for="ev in evaluations.data" :key="ev.id" class="hover:bg-slate-50/50 transition-colors group">
                                    <td class="px-6 py-4">
                                        <div class="flex flex-col">
                                            <span class="font-bold text-slate-900 group-hover:text-indigo-600 transition-colors">{{ ev.title }}</span>
                                            <span class="text-xs text-slate-500 font-medium truncate max-w-xs mt-0.5">{{ ev.subject || 'Aucune matière précisée' }}</span>
                                        </div>
                                    </td>
                                    <td class="px-6 py-4">
                                        <div class="flex flex-col">
                                            <span class="font-bold text-slate-700">{{ ev.classroom?.name }}</span>
                                            <span class="text-[11px] text-slate-400">{{ ev.classroom?.academic_level?.name }}</span>
                                        </div>
                                    </td>
                                    <td class="px-6 py-4 text-center">
                                        <div class="flex items-center justify-center gap-3">
                                            <div class="flex flex-col items-center" title="Durée">
                                                <svg class="size-3.5 text-slate-400 mb-0.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" /></svg>
                                                <span class="text-[11px] font-bold text-slate-600">{{ ev.time_limit_minutes }}m</span>
                                            </div>
                                            <div class="flex flex-col items-center" title="Questions">
                                                <svg class="size-3.5 text-slate-400 mb-0.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M8.228 9c.549-1.165 2.03-2 3.772-2 2.21 0 4 1.343 4 3 0 1.4-1.278 2.575-3.006 2.907-.542.104-.994.54-.994 1.093m0 3h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z" /></svg>
                                                <span class="text-[11px] font-bold text-slate-600">{{ ev.questions_count }}</span>
                                            </div>
                                            <div class="flex flex-col items-center" title="Tentatives">
                                                <svg class="size-3.5 text-slate-400 mb-0.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M12 4.354a4 4 0 110 5.292M15 21H3v-1a6 6 0 0112 0v1zm0 0h6v-1a6 6 0 00-9-5.197M13 7a4 4 0 11-8 0 4 4 0 018 0z" /></svg>
                                                <span class="text-[11px] font-bold text-slate-600">{{ ev.attempts_count }}</span>
                                            </div>
                                        </div>
                                    </td>
                                    <td class="px-6 py-4 text-center">
                                        <button @click="togglePublish(ev.id)"
                                            :class="ev.is_published ? 'bg-emerald-50 text-emerald-600 ring-1 ring-emerald-200' : 'bg-slate-100 text-slate-500 ring-1 ring-slate-200'"
                                            class="px-3 py-1 rounded-full text-[10px] font-bold uppercase tracking-wider transition-all hover:scale-105">
                                            {{ ev.is_published ? 'Publiée' : 'Brouillon' }}
                                        </button>
                                    </td>
                                    <td class="px-6 py-4">
                                        <div class="flex items-center justify-end gap-3">
                                            <Link v-if="ev.is_published" :href="route('admin.evaluations.send', ev.id)" 
                                                class="text-xs font-bold text-emerald-600 bg-emerald-50 hover:bg-emerald-100 px-3 py-1.5 rounded-lg transition-colors">
                                                Envoyer
                                            </Link>
                                            <Link :href="route('admin.evaluations.attempts', ev.id)" class="text-xs font-bold text-indigo-600 hover:bg-indigo-50 px-3 py-1.5 rounded-lg transition-colors">Copies</Link>
                                            <Link :href="route('admin.evaluations.edit', ev.id)" class="text-xs font-bold text-slate-600 hover:bg-slate-100 px-3 py-1.5 rounded-lg transition-colors">Éditer</Link>
                                            <button @click="deleteEvaluation(ev.id)" class="text-xs font-bold text-rose-500 hover:bg-rose-50 px-3 py-1.5 rounded-lg transition-colors">Supprimer</button>
                                        </div>
                                    </td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>
                
                <!-- Pagination -->
                <div v-if="evaluations.links && evaluations.links.length > 3" class="flex justify-center mt-6">
                    <div class="flex gap-1">
                        <template v-for="(link, i) in evaluations.links" :key="i">
                            <Link v-if="link.url" :href="link.url" v-html="link.label"
                                class="px-3 py-1.5 rounded-lg text-sm font-medium transition-colors"
                                :class="link.active ? 'bg-indigo-600 text-white' : 'bg-white text-slate-600 border border-slate-200 hover:bg-slate-50'"
                            />
                            <span v-else v-html="link.label" class="px-3 py-1.5 rounded-lg text-sm font-medium text-slate-400 bg-slate-50 border border-slate-100"></span>
                        </template>
                    </div>
                </div>
            </div>
        </div>
    </AuthenticatedLayout>
</template>
