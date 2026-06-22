<script setup>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import { Head, useForm, Link, router } from '@inertiajs/vue3';
import { computed, ref, onMounted } from 'vue';
import draggable from 'vuedraggable';

const props = defineProps({ evaluation: Object, classes: Array });

const isEdit = !!props.evaluation;
const currentStep = ref(1);

function togglePublish() {
    router.post(route('admin.evaluations.publish', props.evaluation.id), {}, { preserveScroll: true });
}

function mapQuestion(q) {
    return {
        type: q.type,
        statement: q.statement,
        points: q.points,
        multiple_answers: q.multiple_answers ?? false,
        choices: (q.choices ?? []).map(c => ({ text: c.text, is_correct: c.is_correct })),
        id: q.id || Math.random().toString(36).substr(2, 9),
    };
}

const form = useForm({
    classroom_id: props.evaluation?.classroom_id ?? '',
    title: props.evaluation?.title ?? '',
    subject: props.evaluation?.subject ?? '',
    statement: props.evaluation?.statement ?? '',
    time_limit_minutes: props.evaluation?.time_limit_minutes ?? 30,
    available_until: props.evaluation?.available_until?.substring(0, 16) ?? '',
    attachment: null,
    questions: props.evaluation?.questions?.map(mapQuestion) ?? [
        { id: 'q1', type: 'mcq', statement: '', points: 1, multiple_answers: false, choices: [{ text: '', is_correct: false }, { text: '', is_correct: false }] },
    ],
});

const totalPoints = computed(() => form.questions.reduce((sum, q) => sum + (Number(q.points) || 0), 0));

function addQuestion() {
    form.questions.push({ 
        id: Math.random().toString(36).substr(2, 9),
        type: 'mcq', 
        statement: '', 
        points: 1, 
        multiple_answers: false, 
        choices: [{ text: '', is_correct: false }, { text: '', is_correct: false }] 
    });
}
function removeQuestion(i) {
    form.questions.splice(i, 1);
}
function addChoice(qi) {
    form.questions[qi].choices.push({ text: '', is_correct: false });
}
function removeChoice(qi, ci) {
    form.questions[qi].choices.splice(ci, 1);
}
function onFile(e) {
    form.attachment = e.target.files[0] ?? null;
}

function submit() {
    if (isEdit) {
        form.transform(data => ({ ...data, _method: 'PUT' })).post(route('admin.evaluations.update', props.evaluation.id));
    } else {
        form.post(route('admin.evaluations.store'));
    }
}

function nextStep() {
    if (currentStep.value < 3) currentStep.value++;
}

function prevStep() {
    if (currentStep.value > 1) currentStep.value--;
}

const steps = [
    { id: 1, title: 'Informations' },
    { id: 2, title: 'Paramètres' },
    { id: 3, title: 'Questions' },
];
</script>

<template>
    <Head :title="isEdit ? 'Éditer l\'évaluation' : 'Nouvelle évaluation'" />
    <AuthenticatedLayout>
        <template #header>
            <div class="flex items-center justify-between">
                <div>
                    <h2 class="text-xl font-bold text-slate-900 tracking-tight">{{ isEdit ? 'Éditer l\'évaluation' : 'Nouvelle évaluation' }}</h2>
                    <p class="text-xs text-slate-500 font-medium mt-0.5">{{ isEdit ? form.title : 'Configurez votre examen' }}</p>
                </div>
            </div>
        </template>

        <div class="py-6">
            <div class="mx-auto max-w-4xl px-4 sm:px-6 lg:px-8 space-y-6">
                
                <!-- Status Bar for Edit Mode -->
                <div v-if="isEdit" class="bg-white rounded-2xl border border-slate-100 p-5 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-4 shadow-sm"
                    :class="evaluation.is_published ? 'border-l-4 border-l-emerald-400' : 'border-l-4 border-l-slate-300'">
                    <div class="flex items-center gap-3">
                        <div class="size-10 rounded-full flex items-center justify-center" :class="evaluation.is_published ? 'bg-emerald-100 text-emerald-600' : 'bg-slate-100 text-slate-500'">
                            <svg v-if="evaluation.is_published" class="size-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" /><path stroke-linecap="round" stroke-linejoin="round" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z" /></svg>
                            <svg v-else class="size-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M13.875 18.825A10.05 10.05 0 0112 19c-4.478 0-8.268-2.943-9.543-7a9.97 9.97 0 011.563-3.029m5.858.908a3 3 0 114.243 4.243M9.878 9.878l4.242 4.242M9.88 9.88l-3.29-3.29m7.532 7.532l3.29 3.29M3 3l3.59 3.59m0 0A9.953 9.953 0 0112 5c4.478 0 8.268 2.943 9.543 7a10.025 10.025 0 01-4.132 5.411m0 0L21 21" /></svg>
                        </div>
                        <div>
                            <p class="text-[11px] font-bold uppercase tracking-widest text-slate-400">Statut actuel</p>
                            <p class="font-bold text-sm" :class="evaluation.is_published ? 'text-emerald-600' : 'text-slate-600'">
                                {{ evaluation.is_published ? 'Publiée (Visible)' : 'Brouillon (Non visible)' }}
                            </p>
                        </div>
                    </div>
                    <div class="flex items-center gap-2 w-full sm:w-auto">
                        <Link v-if="evaluation.is_published" :href="route('admin.evaluations.send', evaluation.id)"
                            class="px-4 py-2 rounded-xl font-bold text-xs bg-indigo-600 text-white hover:bg-indigo-500 transition-all flex items-center justify-center flex-1 sm:flex-none text-center">
                            Envoyer aux étudiants
                        </Link>
                        <button type="button" @click="togglePublish"
                            :class="evaluation.is_published ? 'bg-slate-100 text-slate-700 hover:bg-slate-200' : 'bg-emerald-600 text-white hover:bg-emerald-500 shadow-lg shadow-emerald-200/50'"
                            class="px-4 py-2 rounded-xl font-bold text-xs transition-all flex-1 sm:flex-none text-center">
                            {{ evaluation.is_published ? 'Dépublier' : 'Publier' }}
                        </button>
                    </div>
                </div>
                <div v-else class="bg-indigo-50/50 border border-indigo-100 rounded-xl p-4 flex items-center gap-3">
                    <svg class="size-5 text-indigo-400" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z" /></svg>
                    <p class="text-[12px] text-indigo-800 font-medium">L'évaluation sera créée en tant que brouillon. Vous pourrez la publier plus tard.</p>
                </div>

                <form @submit.prevent="submit" class="bg-white rounded-3xl shadow-sm border border-slate-100 overflow-hidden">
                    
                    <!-- Stepper Header -->
                    <div class="flex border-b border-slate-100">
                        <button v-for="step in steps" :key="step.id" type="button" 
                            @click="currentStep = step.id"
                            class="flex-1 py-4 text-center text-xs font-bold uppercase tracking-widest relative transition-colors"
                            :class="currentStep === step.id ? 'text-indigo-600 bg-indigo-50/30' : 'text-slate-400 hover:text-slate-600 hover:bg-slate-50'">
                            <span class="flex items-center justify-center gap-2">
                                <span class="size-5 rounded-full flex items-center justify-center text-[10px]"
                                      :class="currentStep === step.id ? 'bg-indigo-600 text-white' : 'bg-slate-200 text-slate-500'">
                                    {{ step.id }}
                                </span>
                                <span class="hidden sm:inline">{{ step.title }}</span>
                            </span>
                            <div v-if="currentStep === step.id" class="absolute bottom-0 left-0 w-full h-0.5 bg-indigo-600"></div>
                        </button>
                    </div>

                    <div class="p-6 sm:p-8">
                        <!-- Step 1: Informations -->
                        <div v-show="currentStep === 1" class="space-y-6 animate-reveal">
                            <div class="flex items-center gap-3 border-b border-slate-100 pb-4">
                                <div class="size-8 rounded-lg bg-indigo-100 flex items-center justify-center">
                                    <svg class="size-4 text-indigo-600" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z" /></svg>
                                </div>
                                <h3 class="text-sm font-bold text-slate-800 uppercase tracking-wider">Informations générales</h3>
                            </div>
                            
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                                <div>
                                    <label class="block text-[11px] font-bold uppercase tracking-widest text-slate-500 mb-2">Titre de l'évaluation</label>
                                    <input v-model="form.title" type="text" class="w-full rounded-xl border-slate-200 text-sm focus:ring-indigo-500 focus:border-indigo-500 bg-slate-50 focus:bg-white transition-colors" placeholder="Ex: Examen Final React" />
                                    <p v-if="form.errors.title" class="text-rose-500 text-xs mt-1 font-medium">{{ form.errors.title }}</p>
                                </div>
                                <div>
                                    <label class="block text-[11px] font-bold uppercase tracking-widest text-slate-500 mb-2">Matière / Sujet (Optionnel)</label>
                                    <input v-model="form.subject" type="text" class="w-full rounded-xl border-slate-200 text-sm focus:ring-indigo-500 focus:border-indigo-500 bg-slate-50 focus:bg-white transition-colors" placeholder="Ex: Développement Frontend" />
                                </div>
                                <div class="sm:col-span-2">
                                    <label class="block text-[11px] font-bold uppercase tracking-widest text-slate-500 mb-2">Classe assignée</label>
                                    <select v-model="form.classroom_id" class="w-full rounded-xl border-slate-200 text-sm focus:ring-indigo-500 focus:border-indigo-500 bg-slate-50 focus:bg-white transition-colors">
                                        <option value="" disabled>Sélectionnez la classe qui passera cet examen</option>
                                        <option v-for="c in classes" :key="c.id" :value="c.id">{{ c.name }} — {{ c.academic_level?.name }}</option>
                                    </select>
                                    <p v-if="form.errors.classroom_id" class="text-rose-500 text-xs mt-1 font-medium">{{ form.errors.classroom_id }}</p>
                                </div>
                            </div>
                        </div>

                        <!-- Step 2: Paramètres -->
                        <div v-show="currentStep === 2" class="space-y-6 animate-reveal">
                            <div class="flex items-center gap-3 border-b border-slate-100 pb-4">
                                <div class="size-8 rounded-lg bg-indigo-100 flex items-center justify-center">
                                    <svg class="size-4 text-indigo-600" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M12 6V4m0 2a2 2 0 100 4m0-4a2 2 0 110 4m-6 8a2 2 0 100-4m0 4a2 2 0 110-4m0 4v2m0-6V4m6 6v10m6-2a2 2 0 100-4m0 4a2 2 0 110-4m0 4v2m0-6V4" /></svg>
                                </div>
                                <h3 class="text-sm font-bold text-slate-800 uppercase tracking-wider">Paramètres et consignes</h3>
                            </div>

                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                                <div>
                                    <label class="block text-[11px] font-bold uppercase tracking-widest text-slate-500 mb-2">Temps imparti (minutes)</label>
                                    <div class="relative">
                                        <input v-model="form.time_limit_minutes" type="number" min="1" class="w-full rounded-xl border-slate-200 text-sm focus:ring-indigo-500 focus:border-indigo-500 bg-slate-50 focus:bg-white transition-colors pl-10" />
                                        <svg class="size-4 text-slate-400 absolute left-3 top-3" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" /></svg>
                                    </div>
                                    <p v-if="form.errors.time_limit_minutes" class="text-rose-500 text-xs mt-1 font-medium">{{ form.errors.time_limit_minutes }}</p>
                                </div>
                                <div>
                                    <label class="block text-[11px] font-bold uppercase tracking-widest text-slate-500 mb-2">Disponible jusqu'au (Optionnel)</label>
                                    <input v-model="form.available_until" type="datetime-local" class="w-full rounded-xl border-slate-200 text-sm focus:ring-indigo-500 focus:border-indigo-500 bg-slate-50 focus:bg-white transition-colors" />
                                </div>
                            </div>

                            <div>
                                <label class="block text-[11px] font-bold uppercase tracking-widest text-slate-500 mb-2">Consignes et énoncé</label>
                                <textarea v-model="form.statement" rows="4" class="w-full rounded-xl border-slate-200 text-sm focus:ring-indigo-500 focus:border-indigo-500 bg-slate-50 focus:bg-white transition-colors" placeholder="Décrivez les instructions, règles de l'examen, etc..."></textarea>
                                <p v-if="form.errors.statement" class="text-rose-500 text-xs mt-1 font-medium">{{ form.errors.statement }}</p>
                            </div>

                            <div class="p-5 border border-dashed border-slate-300 rounded-xl bg-slate-50/50 hover:bg-slate-50 transition-colors">
                                <label class="block text-[11px] font-bold uppercase tracking-widest text-slate-500 mb-2">Pièce jointe (Optionnel)</label>
                                <input type="file" accept="image/*,application/pdf" @change="onFile" class="text-sm text-slate-500 file:mr-4 file:py-2 file:px-4 file:rounded-full file:border-0 file:text-xs file:font-bold file:bg-indigo-50 file:text-indigo-600 hover:file:bg-indigo-100 transition-colors" />
                                <p v-if="isEdit && evaluation.attachment_path" class="text-[11px] text-slate-400 mt-2 flex items-center gap-2">
                                    <svg class="size-4 text-indigo-500" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15.172 7l-6.586 6.586a2 2 0 102.828 2.828l6.414-6.586a4 4 0 00-5.656-5.656l-6.415 6.585a6 6 0 108.486 8.486L20.5 13" /></svg>
                                    Fichier actuel : <a :href="`/storage/${evaluation.attachment_path}`" target="_blank" class="text-indigo-600 font-bold hover:underline">voir le fichier</a>
                                </p>
                                <p v-if="form.errors.attachment" class="text-rose-500 text-xs mt-1 font-medium">{{ form.errors.attachment }}</p>
                            </div>
                        </div>

                        <!-- Step 3: Questions -->
                        <div v-show="currentStep === 3" class="space-y-6 animate-reveal">
                            <div class="flex flex-col sm:flex-row items-start sm:items-center justify-between gap-4 border-b border-slate-100 pb-4">
                                <div class="flex items-center gap-3">
                                    <div class="size-8 rounded-lg bg-indigo-100 flex items-center justify-center">
                                        <svg class="size-4 text-indigo-600" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M8.228 9c.549-1.165 2.03-2 3.772-2 2.21 0 4 1.343 4 3 0 1.4-1.278 2.575-3.006 2.907-.542.104-.994.54-.994 1.093m0 3h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z" /></svg>
                                    </div>
                                    <div>
                                        <h3 class="text-sm font-bold text-slate-800 uppercase tracking-wider">Création des questions</h3>
                                        <p class="text-[11px] font-bold text-slate-400 mt-0.5">Total : <span class="text-indigo-600">{{ totalPoints }} points</span></p>
                                    </div>
                                </div>
                                <button type="button" @click="addQuestion" class="px-4 py-2 bg-indigo-50 text-indigo-600 rounded-lg text-xs font-bold hover:bg-indigo-100 transition-colors flex items-center gap-2">
                                    <svg class="size-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="3"><path stroke-linecap="round" stroke-linejoin="round" d="M12 4v16m8-8H4" /></svg>
                                    Nouvelle question
                                </button>
                            </div>

                            <p v-if="form.errors.questions" class="text-rose-500 text-xs font-medium bg-rose-50 p-3 rounded-lg">{{ form.errors.questions }}</p>

                            <div class="space-y-6">
                                <!-- Replaced draggble with normal array to avoid vuedraggable issue if not installed or complex -->
                                <div v-for="(q, qi) in form.questions" :key="q.id" class="border border-slate-200 rounded-2xl overflow-hidden bg-white shadow-sm transition-all hover:shadow-md">
                                    
                                    <!-- Question Header -->
                                    <div class="bg-slate-50 border-b border-slate-100 px-5 py-3 flex items-center justify-between">
                                        <div class="flex items-center gap-3">
                                            <span class="size-6 rounded-full bg-slate-200 text-slate-600 font-bold text-[10px] flex items-center justify-center">{{ qi + 1 }}</span>
                                            <span class="text-[11px] font-black uppercase tracking-widest" :class="q.type === 'mcq' ? 'text-indigo-600' : 'text-emerald-600'">
                                                {{ q.type === 'mcq' ? 'QCM' : 'Texte Libre' }}
                                            </span>
                                        </div>
                                        <button type="button" @click="removeQuestion(qi)" class="text-slate-400 hover:text-rose-500 p-1 rounded-md transition-colors" title="Supprimer la question">
                                            <svg class="size-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16" /></svg>
                                        </button>
                                    </div>

                                    <!-- Question Body -->
                                    <div class="p-5 space-y-5">
                                        <div class="grid grid-cols-1 sm:grid-cols-4 gap-4">
                                            <div class="sm:col-span-3">
                                                <label class="block text-[10px] font-bold uppercase tracking-widest text-slate-500 mb-1">Énoncé de la question</label>
                                                <textarea v-model="q.statement" rows="2" class="w-full rounded-xl border-slate-200 text-sm focus:ring-indigo-500 focus:border-indigo-500 bg-slate-50 focus:bg-white transition-colors" placeholder="Tapez la question ici..."></textarea>
                                            </div>
                                            <div class="space-y-4">
                                                <div>
                                                    <label class="block text-[10px] font-bold uppercase tracking-widest text-slate-500 mb-1">Type</label>
                                                    <select v-model="q.type" class="w-full rounded-xl border-slate-200 text-sm focus:ring-indigo-500 focus:border-indigo-500 bg-slate-50 focus:bg-white transition-colors">
                                                        <option value="mcq">QCM</option>
                                                        <option value="text">Réponse libre</option>
                                                    </select>
                                                </div>
                                                <div>
                                                    <label class="block text-[10px] font-bold uppercase tracking-widest text-slate-500 mb-1">Points</label>
                                                    <input v-model="q.points" type="number" min="1" class="w-full rounded-xl border-slate-200 text-sm focus:ring-indigo-500 focus:border-indigo-500 bg-slate-50 focus:bg-white transition-colors" />
                                                </div>
                                            </div>
                                        </div>

                                        <!-- Choices for MCQ -->
                                        <div v-if="q.type === 'mcq'" class="bg-slate-50/50 rounded-xl p-4 border border-slate-100">
                                            <div class="flex items-center justify-between mb-3">
                                                <label class="block text-[10px] font-bold uppercase tracking-widest text-slate-500">Choix de réponse</label>
                                                <label class="flex items-center gap-2 text-[11px] font-bold text-slate-600 cursor-pointer">
                                                    <input type="checkbox" v-model="q.multiple_answers" class="rounded border-slate-300 text-indigo-600 focus:ring-indigo-500" />
                                                    Plusieurs bonnes réponses
                                                </label>
                                            </div>
                                            <div class="space-y-2">
                                                <div v-for="(c, ci) in q.choices" :key="ci" class="flex items-center gap-3 bg-white p-2 rounded-lg border border-slate-200 shadow-sm transition-all focus-within:border-indigo-300 focus-within:ring-1 focus-within:ring-indigo-300">
                                                    <div class="pl-2">
                                                        <input type="checkbox" v-model="c.is_correct" title="Cocher si c'est une bonne réponse" class="size-4 rounded border-slate-300 text-emerald-500 focus:ring-emerald-500 cursor-pointer" />
                                                    </div>
                                                    <input v-model="c.text" type="text" placeholder="Texte de l'option..." class="flex-1 border-0 focus:ring-0 text-sm p-1" />
                                                    <button type="button" @click="removeChoice(qi, ci)" class="text-slate-300 hover:text-rose-500 p-1.5 rounded-md hover:bg-rose-50 transition-colors" title="Retirer ce choix">
                                                        <svg class="size-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" /></svg>
                                                    </button>
                                                </div>
                                                <button type="button" @click="addChoice(qi)" class="text-[11px] font-bold text-indigo-600 hover:text-indigo-800 mt-2 px-1 flex items-center gap-1">
                                                    <svg class="size-3" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="3"><path stroke-linecap="round" stroke-linejoin="round" d="M12 4v16m8-8H4" /></svg>
                                                    Ajouter une option
                                                </button>
                                            </div>
                                        </div>
                                        <div v-else class="bg-emerald-50/50 rounded-xl p-4 border border-emerald-100 flex items-center gap-3">
                                            <svg class="size-5 text-emerald-500" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z" /></svg>
                                            <p class="text-xs text-emerald-800 font-medium">L'étudiant devra répondre par un texte libre. Cette question devra être corrigée manuellement.</p>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>

                    </div>

                    <!-- Footer / Actions -->
                    <div class="bg-slate-50 border-t border-slate-100 p-4 px-6 flex items-center justify-between">
                        <button type="button" @click="prevStep" :class="currentStep === 1 ? 'invisible' : ''" class="px-5 py-2.5 rounded-xl font-bold text-xs text-slate-600 bg-white border border-slate-200 hover:bg-slate-50 transition-colors">
                            Retour
                        </button>
                        
                        <div class="flex items-center gap-3">
                            <Link :href="route('admin.evaluations.index')" class="text-xs font-bold text-slate-500 hover:text-slate-800 px-3">Annuler</Link>
                            
                            <button v-if="currentStep < 3" type="button" @click="nextStep" class="bg-slate-900 text-white px-6 py-2.5 rounded-xl hover:bg-slate-800 font-bold text-xs shadow-lg shadow-slate-200/50 transition-all">
                                Continuer
                            </button>
                            
                            <button v-if="currentStep === 3" type="submit" :disabled="form.processing" class="bg-indigo-600 text-white px-6 py-2.5 rounded-xl hover:bg-indigo-500 font-bold text-xs shadow-lg shadow-indigo-200/50 disabled:opacity-50 transition-all flex items-center gap-2">
                                <svg v-if="form.processing" class="animate-spin size-3.5" fill="none" viewBox="0 0 24 24"><circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle><path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path></svg>
                                {{ isEdit ? 'Enregistrer les modifications' : 'Créer l\'évaluation' }}
                            </button>
                        </div>
                    </div>
                </form>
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
