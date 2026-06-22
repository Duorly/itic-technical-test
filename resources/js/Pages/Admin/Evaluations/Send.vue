<script setup>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import { Head, Link, useForm } from '@inertiajs/vue3';
import { computed, ref } from 'vue';
import axios from 'axios';

const props = defineProps({ evaluation: Object, students: Array });

const form = useForm({ student_ids: [] });

const copiedId = ref(null);
const linkLoadingId = ref(null);
const searchQuery = ref('');

async function copyToClipboard(text) {
    try {
        if (navigator.clipboard && window.isSecureContext) {
            await navigator.clipboard.writeText(text);
            return true;
        }
    } catch (e) { /* fall through to legacy */ }

    try {
        const ta = document.createElement('textarea');
        ta.value = text;
        ta.style.position = 'fixed';
        ta.style.opacity = '0';
        document.body.appendChild(ta);
        ta.focus();
        ta.select();
        const ok = document.execCommand('copy');
        document.body.removeChild(ta);
        return ok;
    } catch (e) {
        return false;
    }
}

async function copyLink(student) {
    linkLoadingId.value = student.id;
    let url;
    try {
        const res = await axios.post(route('admin.evaluations.student-link', [props.evaluation.id, student.id]));
        url = res.data.url;
    } catch (e) {
        console.error('student-link generation failed', e);
        alert('Impossible de générer le lien (' + (e.response?.status ?? 'réseau') + ').');
        linkLoadingId.value = null;
        return;
    }
    linkLoadingId.value = null;

    const copied = await copyToClipboard(url);
    if (copied) {
        copiedId.value = student.id;
        setTimeout(() => { if (copiedId.value === student.id) copiedId.value = null; }, 1800);
    } else {
        window.prompt('Copiez le lien de l\'évaluation :', url);
    }
}

const filteredStudents = computed(() => {
    if (!searchQuery.value) return props.students;
    const q = searchQuery.value.toLowerCase();
    return props.students.filter(s => 
        (s.first_name + ' ' + s.last_name).toLowerCase().includes(q) ||
        s.email.toLowerCase().includes(q)
    );
});

const allVisibleSelected = computed(() => {
    return filteredStudents.value.length > 0 && filteredStudents.value.every(s => form.student_ids.includes(s.id));
});

function toggleAllVisible() {
    if (allVisibleSelected.value) {
        // Deselect all visible
        const visibleIds = filteredStudents.value.map(s => s.id);
        form.student_ids = form.student_ids.filter(id => !visibleIds.includes(id));
    } else {
        // Select all visible
        const visibleIds = filteredStudents.value.map(s => s.id);
        form.student_ids = Array.from(new Set([...form.student_ids, ...visibleIds]));
    }
}

function selectNotYetInvited() {
    const notInvitedIds = props.students.filter(s => !s.invited_at).map(s => s.id);
    form.student_ids = Array.from(new Set([...form.student_ids, ...notInvitedIds]));
}

function send() {
    if (form.student_ids.length === 0) return;
    form.post(route('admin.evaluations.send.store', props.evaluation.id), {
        preserveScroll: true,
        onSuccess: () => form.reset('student_ids'),
    });
}

const statusLabel = {
    pending: 'Non commencée', in_progress: 'En cours', completed: 'Terminée',
    pending_review: 'À corriger', expired: 'Expirée',
};
</script>

<template>
    <Head :title="`Envoyer — ${evaluation.title}`" />
    <AuthenticatedLayout>
        <template #header>
            <div class="flex items-center justify-between gap-4">
                <div class="flex items-center gap-4">
                    <Link :href="route('admin.evaluations.index')" class="size-8 rounded-full bg-slate-100 flex items-center justify-center text-slate-500 hover:bg-slate-200 transition-colors">
                        <svg class="size-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M10 19l-7-7m0 0l7-7m-7 7h18" /></svg>
                    </Link>
                    <div>
                        <h2 class="text-xl font-bold text-slate-900 tracking-tight">Envoyer l'évaluation</h2>
                        <p class="text-xs text-slate-500 font-medium mt-0.5">{{ evaluation.title }} <span class="mx-1 text-slate-300">•</span> {{ evaluation.classroom.name }} ({{ evaluation.classroom.academic_level?.name || 'Niveau inconnu' }})</p>
                    </div>
                </div>
            </div>
        </template>

        <div class="py-6 animate-reveal">
            <div class="mx-auto max-w-4xl px-4 sm:px-6 lg:px-8 space-y-6">

                <!-- Alert if not published -->
                <div v-if="!evaluation.is_published" class="bg-amber-50 border border-amber-200 rounded-2xl p-5 flex items-start gap-4">
                    <div class="size-10 rounded-full bg-amber-100 flex items-center justify-center shrink-0">
                        <svg class="size-5 text-amber-600" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z" /></svg>
                    </div>
                    <div>
                        <p class="font-bold text-amber-800 text-sm">Attention : Cette évaluation est en brouillon</p>
                        <p class="text-amber-700 text-xs mt-1">Vous ne pouvez pas envoyer d'invitations tant que l'évaluation n'est pas publiée.</p>
                        <Link :href="route('admin.evaluations.edit', evaluation.id)" class="inline-flex items-center gap-1 mt-3 px-3 py-1.5 bg-amber-200 text-amber-800 rounded-lg text-xs font-bold hover:bg-amber-300 transition-colors">
                            Aller à l'édition pour publier
                            <svg class="size-3" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M14 5l7 7m0 0l-7 7m7-7H3" /></svg>
                        </Link>
                    </div>
                </div>

                <!-- Main Card -->
                <div class="bg-white rounded-3xl border border-slate-100 shadow-sm overflow-hidden">
                    
                    <!-- Search & Filters Header -->
                    <div class="p-4 sm:p-6 border-b border-slate-100 bg-slate-50/50 space-y-4">
                        <div class="flex flex-col sm:flex-row items-start sm:items-center justify-between gap-4">
                            <div class="relative w-full sm:w-96">
                                <div class="absolute inset-y-0 left-0 pl-3 flex items-center pointer-events-none">
                                    <svg class="size-4 text-slate-400" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                                        <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
                                    </svg>
                                </div>
                                <input v-model="searchQuery" type="text" placeholder="Rechercher un étudiant..."
                                    class="pl-10 w-full rounded-xl border-slate-200 text-sm focus:ring-indigo-500 focus:border-indigo-500 bg-white shadow-sm transition-colors" />
                            </div>
                            
                            <div class="flex items-center gap-3">
                                <span class="text-xs font-bold bg-slate-100 text-slate-600 px-3 py-1.5 rounded-lg">
                                    Sélectionnés : {{ form.student_ids.length }} / {{ students.length }}
                                </span>
                                <button type="button" @click="selectNotYetInvited" class="px-4 py-2 bg-indigo-50 text-indigo-700 rounded-xl text-xs font-bold hover:bg-indigo-100 transition-colors">
                                    Sélectionner les non-invités
                                </button>
                            </div>
                        </div>
                    </div>

                    <!-- Table List -->
                    <div class="overflow-x-auto">
                        <table class="w-full text-sm">
                            <thead>
                                <tr class="bg-white text-slate-500 text-[10px] uppercase tracking-widest font-bold border-b border-slate-100">
                                    <th class="px-6 py-4 w-12 text-center">
                                        <input type="checkbox" :checked="allVisibleSelected" @change="toggleAllVisible" 
                                            class="rounded border-slate-300 text-indigo-600 focus:ring-indigo-500 cursor-pointer" title="Sélectionner tous les résultats" />
                                    </th>
                                    <th class="px-2 py-4 text-left">Étudiant</th>
                                    <th class="px-6 py-4 text-center">Statut</th>
                                    <th class="px-6 py-4 text-right">Dernier Envoi</th>
                                    <th class="px-6 py-4 text-right">Lien direct</th>
                                </tr>
                            </thead>
                            <tbody class="divide-y divide-slate-50">
                                <tr v-if="filteredStudents.length === 0">
                                    <td colspan="5" class="px-6 py-12 text-center">
                                        <p class="text-slate-400 font-medium text-sm">Aucun étudiant ne correspond à cette recherche.</p>
                                    </td>
                                </tr>
                                <tr v-for="s in filteredStudents" :key="s.id" class="hover:bg-slate-50/80 transition-colors" :class="{'bg-indigo-50/30': form.student_ids.includes(s.id)}">
                                    <td class="px-6 py-4 text-center">
                                        <input type="checkbox" :value="s.id" v-model="form.student_ids" class="rounded border-slate-300 text-indigo-600 focus:ring-indigo-500 cursor-pointer" />
                                    </td>
                                    <td class="px-2 py-4">
                                        <div class="flex items-center gap-3">
                                            <div class="size-8 rounded-full bg-gradient-to-br from-indigo-100 to-purple-100 flex items-center justify-center text-indigo-700 font-bold text-xs shrink-0">
                                                {{ s.first_name.charAt(0) }}{{ s.last_name.charAt(0) }}
                                            </div>
                                            <div>
                                                <p class="font-bold text-slate-900">{{ s.first_name }} {{ s.last_name }}</p>
                                                <p class="text-[11px] text-slate-500">{{ s.email }}</p>
                                            </div>
                                        </div>
                                    </td>
                                    <td class="px-6 py-4 text-center">
                                        <span v-if="s.attempt_status" 
                                            class="px-2.5 py-1 rounded-full text-[10px] font-bold uppercase tracking-wider inline-flex items-center justify-center min-w-[100px]"
                                            :class="{
                                                'bg-emerald-50 text-emerald-600': s.attempt_status === 'completed',
                                                'bg-amber-50 text-amber-600': s.attempt_status === 'pending_review',
                                                'bg-indigo-50 text-indigo-600': s.attempt_status === 'in_progress',
                                                'bg-slate-100 text-slate-500': s.attempt_status === 'pending' || s.attempt_status === 'expired'
                                            }">
                                            {{ statusLabel[s.attempt_status] }}
                                        </span>
                                        <span v-else class="text-[10px] text-slate-300 font-medium italic">Aucune tentative</span>
                                    </td>
                                    <td class="px-6 py-4 text-right whitespace-nowrap">
                                        <div v-if="s.invited_at" class="flex flex-col items-end">
                                            <span class="text-xs font-bold text-emerald-600 flex items-center gap-1">
                                                <svg class="size-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" /></svg>
                                                Envoyé
                                            </span>
                                            <span class="text-[10px] text-slate-400">{{ s.invited_at }}</span>
                                        </div>
                                        <span v-else class="text-[11px] text-slate-400 bg-slate-100 px-2 py-1 rounded-md">Jamais</span>
                                    </td>
                                    <td class="px-6 py-4 text-right whitespace-nowrap">
                                        <button type="button" @click="copyLink(s)" :disabled="linkLoadingId === s.id"
                                            class="inline-flex items-center justify-center px-3 py-1.5 rounded-lg text-xs font-bold transition-all"
                                            :class="copiedId === s.id ? 'bg-emerald-500 text-white shadow-md shadow-emerald-200' : 'bg-slate-100 text-slate-600 hover:bg-slate-200 disabled:opacity-50'">
                                            <template v-if="copiedId === s.id">
                                                <svg class="size-3.5 mr-1.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.5"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" /></svg>
                                                Copié !
                                            </template>
                                            <template v-else-if="linkLoadingId === s.id">
                                                <svg class="animate-spin size-3.5 mr-1.5" fill="none" viewBox="0 0 24 24"><circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle><path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path></svg>
                                                Chargement...
                                            </template>
                                            <template v-else>
                                                <svg class="size-3.5 mr-1.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M13.828 10.172a4 4 0 00-5.656 0l-4 4a4 4 0 105.656 5.656l1.102-1.101m-.758-4.899a4 4 0 005.656 0l4-4a4 4 0 00-5.656-5.656l-1.1 1.1" /></svg>
                                                Lien
                                            </template>
                                        </button>
                                    </td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                    
                    <!-- Footer Actions -->
                    <div class="bg-slate-50 border-t border-slate-100 p-5 px-6 flex flex-col sm:flex-row items-center justify-between gap-4">
                        <p class="text-xs text-slate-500 text-center sm:text-left">
                            Un email personnalisé avec le lien de l'examen sera envoyé à chaque étudiant sélectionné.
                        </p>
                        <button @click="send" :disabled="form.processing || form.student_ids.length === 0 || !evaluation.is_published"
                            class="w-full sm:w-auto bg-slate-900 text-white px-6 py-3 rounded-xl hover:bg-slate-800 font-bold text-sm shadow-xl shadow-slate-200/50 transition-all disabled:opacity-40 flex items-center justify-center gap-2">
                            <svg class="size-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M12 19l9 2-9-18-9 18 9-2zm0 0v-8" /></svg>
                            Envoyer à {{ form.student_ids.length }} étudiant(s)
                        </button>
                    </div>
                </div>

            </div>
        </div>
    </AuthenticatedLayout>
</template>

<style scoped>
.animate-reveal {
    animation: reveal 0.4s ease-out forwards;
}
@keyframes reveal {
    0% { opacity: 0; transform: translateY(10px); }
    100% { opacity: 1; transform: translateY(0); }
}
</style>
