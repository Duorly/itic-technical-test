<script setup>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import { Head, Link, router } from '@inertiajs/vue3';
import { ref, computed } from 'vue';

const props = defineProps({ evaluation: Object, attempts: Array });

const expanded = ref(null);
const grades = ref({});

function toggle(attempt) {
    if (expanded.value === attempt.id) {
        expanded.value = null;
        return;
    }
    
    expanded.value = attempt.id;
    grades.value = {};
    for (const ans of attempt.answers) {
        grades.value[ans.id] = ans.points_awarded ?? 0;
    }
}

function questionFor(qid) {
    return props.evaluation.questions.find(q => q.id === qid);
}

function answerFor(attempt, qid) {
    return attempt.answers.find(a => a.evaluation_question_id === qid);
}

function choiceText(qid, ids) {
    const q = questionFor(qid);
    if (!q || !ids || ids.length === 0) return '—';
    return q.choices.filter(c => ids.includes(c.id)).map(c => c.text).join(', ') || '—';
}

function saveGrades(attempt) {
    const textAnswers = attempt.answers.filter(a => questionFor(a.evaluation_question_id)?.type === 'text');
    const payload = textAnswers.map(a => ({ answer_id: a.id, points_awarded: Number(grades.value[a.id]) || 0 }));
    router.post(route('admin.attempts.grade', attempt.id), { grades: payload }, { 
        preserveScroll: true,
        onSuccess: () => {
            // Optional: Show a toast or notification here
        }
    });
}

const statusLabel = {
    pending: 'Non commencée', 
    in_progress: 'En cours', 
    completed: 'Terminée',
    pending_review: 'À corriger', 
    expired: 'Expirée',
};

const getScorePercentage = (attempt) => {
    if (attempt.points_total == null || attempt.points_total === 0) return 0;
    return Math.round((attempt.points_earned / attempt.points_total) * 100);
};

const getScoreColor = (percentage) => {
    if (percentage >= 80) return 'bg-emerald-500';
    if (percentage >= 50) return 'bg-amber-500';
    return 'bg-rose-500';
};
</script>

<template>
    <Head :title="`Copies — ${evaluation.title}`" />
    <AuthenticatedLayout>
        <template #header>
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                <div class="flex items-center gap-4">
                    <Link :href="route('admin.evaluations.index')" class="size-8 rounded-full bg-slate-100 flex items-center justify-center text-slate-500 hover:bg-slate-200 transition-colors">
                        <svg class="size-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M10 19l-7-7m0 0l7-7m-7 7h18" /></svg>
                    </Link>
                    <div>
                        <h2 class="text-xl font-bold text-slate-900 tracking-tight">Copies de l'évaluation</h2>
                        <p class="text-xs text-slate-500 font-medium mt-0.5">{{ evaluation.title }} <span class="mx-1 text-slate-300">•</span> {{ attempts.length }} tentative(s)</p>
                    </div>
                </div>
            </div>
        </template>

        <div class="py-6 animate-reveal">
            <div class="mx-auto max-w-5xl px-4 sm:px-6 lg:px-8 space-y-4">
                
                <div v-if="attempts.length === 0" class="bg-white rounded-3xl border border-slate-100 p-12 text-center shadow-sm">
                    <div class="size-16 mx-auto bg-slate-50 rounded-full flex items-center justify-center mb-4">
                        <svg class="size-8 text-slate-300" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.5"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" /></svg>
                    </div>
                    <h3 class="text-lg font-bold text-slate-700">Aucune tentative</h3>
                    <p class="text-sm text-slate-500 mt-1">Les étudiants n'ont pas encore commencé cette évaluation.</p>
                </div>

                <div v-for="attempt in attempts" :key="attempt.id" 
                    class="bg-white rounded-2xl border transition-all shadow-sm overflow-hidden"
                    :class="expanded === attempt.id ? 'border-indigo-200 ring-1 ring-indigo-100' : 'border-slate-100 hover:border-slate-200'">
                    
                    <!-- Accordion Header -->
                    <button @click="toggle(attempt)" class="w-full px-6 py-5 flex flex-col sm:flex-row sm:items-center justify-between gap-4 text-left hover:bg-slate-50/50 transition-colors">
                        <div class="flex items-center gap-4">
                            <div class="size-10 rounded-full bg-gradient-to-br from-indigo-100 to-purple-100 flex items-center justify-center text-indigo-700 font-bold text-sm shrink-0 shadow-inner">
                                {{ attempt.student?.first_name.charAt(0) }}{{ attempt.student?.last_name.charAt(0) }}
                            </div>
                            <div>
                                <span class="font-bold text-slate-900 text-sm block">{{ attempt.student?.first_name }} {{ attempt.student?.last_name }}</span>
                                <span class="text-[11px] text-slate-500 block">{{ attempt.student?.email }}</span>
                            </div>
                        </div>

                        <div class="flex items-center gap-6">
                            <!-- Status Badge -->
                            <span class="px-3 py-1.5 rounded-full text-[10px] font-bold uppercase tracking-wider flex items-center gap-1.5"
                                :class="{
                                    'bg-amber-50 text-amber-600 ring-1 ring-amber-200/50': attempt.status === 'pending_review',
                                    'bg-emerald-50 text-emerald-600 ring-1 ring-emerald-200/50': attempt.status === 'completed',
                                    'bg-indigo-50 text-indigo-600 ring-1 ring-indigo-200/50': attempt.status === 'in_progress',
                                    'bg-slate-100 text-slate-500 ring-1 ring-slate-200/50': attempt.status === 'pending' || attempt.status === 'expired'
                                }">
                                <span class="size-1.5 rounded-full" 
                                    :class="attempt.status === 'pending_review' ? 'bg-amber-500' : (attempt.status === 'completed' ? 'bg-emerald-500' : 'bg-slate-400')">
                                </span>
                                {{ statusLabel[attempt.status] }}
                            </span>

                            <!-- Score Info -->
                            <div v-if="attempt.points_total != null" class="flex flex-col items-end min-w-[80px]">
                                <span class="text-sm font-black text-slate-800">{{ attempt.points_earned }} <span class="text-xs text-slate-400 font-medium">/ {{ attempt.points_total }} pts</span></span>
                                <div class="w-full h-1.5 bg-slate-100 rounded-full mt-1.5 overflow-hidden">
                                    <div class="h-full rounded-full transition-all duration-1000" 
                                        :class="getScoreColor(getScorePercentage(attempt))"
                                        :style="`width: ${getScorePercentage(attempt)}%`">
                                    </div>
                                </div>
                            </div>
                            <div v-else class="text-[11px] text-slate-400 font-medium italic min-w-[80px] text-right">
                                En attente...
                            </div>
                            
                            <!-- Expand icon -->
                            <svg class="size-5 text-slate-400 transition-transform duration-300" :class="expanded === attempt.id ? 'rotate-180' : ''" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
                            </svg>
                        </div>
                    </button>

                    <!-- Expanded Content -->
                    <div v-if="expanded === attempt.id" class="border-t border-slate-100 bg-slate-50/50 p-6 space-y-6">
                        
                        <div class="flex items-center justify-between mb-2">
                            <h4 class="text-xs font-bold uppercase tracking-widest text-slate-500">Détail des réponses</h4>
                            <div v-if="attempt.status === 'pending_review'" class="flex items-center gap-2 bg-amber-100/50 text-amber-700 px-3 py-1.5 rounded-lg text-xs font-bold border border-amber-200">
                                <svg class="size-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z" /></svg>
                                Des questions à texte libre nécessitent votre correction manuelle.
                            </div>
                        </div>

                        <div v-for="(q, index) in evaluation.questions" :key="q.id" 
                            class="bg-white rounded-xl border p-5 shadow-sm transition-all"
                            :class="{
                                'border-emerald-200': q.type === 'mcq' && answerFor(attempt, q.id)?.is_correct,
                                'border-rose-200': q.type === 'mcq' && !answerFor(attempt, q.id)?.is_correct && answerFor(attempt, q.id),
                                'border-slate-200': q.type === 'text' || !answerFor(attempt, q.id)
                            }">
                            
                            <!-- Question Text -->
                            <div class="flex items-start justify-between gap-4">
                                <div class="flex items-start gap-3">
                                    <span class="size-6 rounded-md bg-slate-100 text-slate-500 font-bold text-[10px] flex items-center justify-center shrink-0 mt-0.5">{{ index + 1 }}</span>
                                    <p class="text-sm font-bold text-slate-800 leading-relaxed">{{ q.statement }}</p>
                                </div>
                                <span class="text-[11px] font-bold uppercase text-slate-400 bg-slate-50 px-2 py-1 rounded-md whitespace-nowrap">{{ q.points }} pts</span>
                            </div>

                            <div class="mt-4 pl-9">
                                <!-- MCQ Answer -->
                                <template v-if="q.type === 'mcq'">
                                    <div class="p-3 rounded-lg flex items-center justify-between"
                                        :class="answerFor(attempt, q.id)?.is_correct ? 'bg-emerald-50 text-emerald-800' : 'bg-rose-50 text-rose-800'">
                                        <div>
                                            <p class="text-[10px] font-bold uppercase tracking-wider mb-1 opacity-70">Réponse choisie :</p>
                                            <p class="text-sm font-medium">{{ choiceText(q.id, answerFor(attempt, q.id)?.selected_choice_ids) }}</p>
                                        </div>
                                        <div class="flex flex-col items-end">
                                            <svg v-if="answerFor(attempt, q.id)?.is_correct" class="size-5 text-emerald-500 mb-1" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" /></svg>
                                            <svg v-else class="size-5 text-rose-500 mb-1" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" /></svg>
                                            <span class="text-[11px] font-bold" :class="answerFor(attempt, q.id)?.is_correct ? 'text-emerald-600' : 'text-rose-600'">
                                                {{ answerFor(attempt, q.id)?.points_awarded ?? 0 }} / {{ q.points }} pts
                                            </span>
                                        </div>
                                    </div>
                                </template>
                                
                                <!-- Free Text Answer -->
                                <template v-else>
                                    <div class="space-y-4">
                                        <div class="bg-slate-50 rounded-lg p-4 border border-slate-100">
                                            <p class="text-[10px] font-bold uppercase tracking-wider text-slate-400 mb-2">Réponse de l'étudiant :</p>
                                            <p class="text-sm text-slate-700 whitespace-pre-wrap">{{ answerFor(attempt, q.id)?.answer_text || '(L\'étudiant n\'a pas répondu)' }}</p>
                                        </div>
                                        
                                        <div v-if="answerFor(attempt, q.id)" class="flex items-center justify-end gap-3 bg-white p-3 rounded-lg border border-slate-200 shadow-sm">
                                            <label class="text-[11px] font-bold uppercase tracking-widest text-slate-500">Points attribués</label>
                                            <div class="relative flex items-center">
                                                <input v-model="grades[answerFor(attempt, q.id).id]" type="number" min="0" :max="q.points" step="0.5"
                                                    class="w-24 rounded-lg border-slate-200 text-sm font-bold text-indigo-600 focus:ring-indigo-500 focus:border-indigo-500 text-right pr-12" />
                                                <span class="absolute right-3 text-xs text-slate-400 font-bold">/ {{ q.points }}</span>
                                            </div>
                                        </div>
                                    </div>
                                </template>
                            </div>
                        </div>

                        <!-- Action Button -->
                        <div class="flex justify-end pt-4 border-t border-slate-200">
                            <button @click="saveGrades(attempt)" class="bg-slate-900 text-white px-6 py-2.5 rounded-xl hover:bg-slate-800 font-bold text-xs shadow-lg shadow-slate-200/50 transition-all flex items-center gap-2">
                                <svg class="size-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" /></svg>
                                Enregistrer la correction
                            </button>
                        </div>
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
