<script>
    import { onMount } from 'svelte';
    import { cvStore } from '$lib/stores/cvStore';
    import Icon from '@iconify/svelte';

    let newHobby = '';
    let isExpanded = true;
    let isRestored = false;

    // Suggestions de loisirs avec icônes associées
    const suggestions = [
        { name: 'Lecture', icon: 'mdi:book-open-page-variant' },
        { name: 'Musique', icon: 'mdi:music' },
        { name: 'Football', icon: 'mdi:soccer' },
        { name: 'Basketball', icon: 'mdi:basketball' },
        { name: 'Course à pied', icon: 'mdi:run' },
        { name: 'Vélo', icon: 'mdi:bike' },
        { name: 'Yoga', icon: 'mdi:yoga' },
        { name: 'Photographie', icon: 'mdi:camera' },
        { name: 'Peinture', icon: 'mdi:palette' },
        { name: 'Guitare', icon: 'mdi:guitar' },
        { name: 'Jeux vidéo', icon: 'mdi:gamepad-variant' },
        { name: 'Échecs', icon: 'mdi:chess-knight' },
        { name: 'Cuisine', icon: 'mdi:cooking' },
        { name: 'Voyages', icon: 'mdi:airplane' },
        { name: 'Randonnée', icon: 'mdi:mountain' },
        { name: 'Natation', icon: 'mdi:swim' },
        { name: 'Tennis', icon: 'mdi:tennis' },
        { name: 'Cinéma', icon: 'mdi:film' },
        { name: 'Programmation', icon: 'mdi:code-tags' },
        { name: 'Jardinage', icon: 'mdi:leaf' }
    ];

    // 🔄 RESTAURATION depuis localStorage au montage
    onMount(() => {
        const saved = localStorage.getItem('cvHobbies');
        if (saved) {
            try {
                const parsed = JSON.parse(saved);
                if (Array.isArray(parsed)) {
                    const validHobbies = parsed.filter(
                        h => h && typeof h === 'object' && h.id && h.name
                    );
                    if (validHobbies.length > 0) {
                        cvStore.update(cv => ({ ...cv, hobbies: validHobbies }));
                    }
                }
            } catch (e) {
                console.error('Erreur lors de la restauration des loisirs :', e);
            }
        }
        isRestored = true;
    });

    // 💾 SAUVEGARDE réactive à chaque modification
    $: if (isRestored && $cvStore.hobbies) {
        localStorage.setItem('cvHobbies', JSON.stringify($cvStore.hobbies));
    }

    // Vérifie si un loisir est déjà ajouté (insensible à la casse)
    function isAlreadyAdded(name) {
        return $cvStore.hobbies.some(
            h => h.name.toLowerCase() === name.toLowerCase()
        );
    }

    // Ajoute une suggestion
    function addSuggestion(suggestion) {
        if (isAlreadyAdded(suggestion.name)) return;

        cvStore.update(cv => ({
            ...cv,
            hobbies: [
                ...cv.hobbies,
                {
                    id: Date.now() + Math.random(),
                    name: suggestion.name,
                    icon: suggestion.icon
                }
            ]
        }));
    }

    // Ajoute un loisir personnalisé
    function addCustomHobby() {
        const trimmed = newHobby.trim();
        if (!trimmed) return;
        if (isAlreadyAdded(trimmed)) {
            newHobby = '';
            return;
        }

        // Vérifie si le loisir correspond à une suggestion existante
        const matchingSuggestion = suggestions.find(
            s => s.name.toLowerCase() === trimmed.toLowerCase()
        );

        cvStore.update(cv => ({
            ...cv,
            hobbies: [
                ...cv.hobbies,
                {
                    id: Date.now() + Math.random(),
                    name: trimmed,
                    icon: matchingSuggestion ? matchingSuggestion.icon : null
                }
            ]
        }));
        newHobby = '';
    }

    function removeHobby(id) {
        cvStore.update(cv => ({
            ...cv,
            hobbies: cv.hobbies.filter(h => h.id !== id)
        }));
    }

    function handleKeydown(event) {
        if (event.key === 'Enter') {
            event.preventDefault();
            addCustomHobby();
        }
    }
</script>

<div class="rounded-2xl border-2 border-neutral-200 bg-white shadow-sm overflow-hidden">
    <!-- Header -->
    <button
        type="button"
        on:click={() => isExpanded = !isExpanded}
        class="w-full flex items-center justify-between p-5 bg-white hover:bg-neutral-50 transition-colors"
    >
        <div class="flex items-center gap-3">
            <div class="flex items-center justify-center w-10 h-10 rounded-xl bg-purple-50 border-2 border-purple-100">
                <Icon icon="mdi:heart-outline" class="w-5 h-5 text-purple-600" />
            </div>
            <div class="text-left">
                <h2 class="text-sm font-black text-black uppercase tracking-wider">Loisirs & Centres d'intérêt</h2>
                <p class="text-[10px] font-semibold text-neutral-500 uppercase tracking-wider">
                    {$cvStore.hobbies.length} loisir{$cvStore.hobbies.length > 1 ? 's' : ''} ajouté{$cvStore.hobbies.length > 1 ? 's' : ''}
                </p>
            </div>
        </div>
        <Icon
            icon="mdi:chevron-down"
            class={`w-5 h-5 text-neutral-500 transition-transform duration-300 ${isExpanded ? 'rotate-180' : ''}`}
        />
    </button>

    <!-- Contenu -->
    {#if isExpanded}
        <div class="p-5 pt-0 border-t-2 border-neutral-100">
            <!-- Liste des loisirs ajoutés -->
            {#if $cvStore.hobbies.length > 0}
                <div class="flex flex-wrap gap-2 mt-4 mb-4">
                    {#each $cvStore.hobbies as hobby (hobby.id)}
                        <span class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-purple-50 border-2 border-purple-100 text-xs font-bold text-neutral-800">
                            {#if hobby.icon}
                                <Icon icon={hobby.icon} class="w-4 h-4 text-purple-600" />
                            {/if}
                            {hobby.name}
                            <button
                                type="button"
                                on:click={() => removeHobby(hobby.id)}
                                class="ml-1 p-0.5 rounded-full hover:bg-red-100 hover:text-red-600 transition-colors"
                                aria-label={`Supprimer ${hobby.name}`}
                            >
                                <Icon icon="mdi:close" class="w-3.5 h-3.5" />
                            </button>
                        </span>
                    {/each}
                </div>
            {:else}
                <p class="text-xs text-neutral-500 italic mt-4 mb-4">
                    Aucun loisir ajouté. Sélectionnez une suggestion ou saisissez le vôtre.
                </p>
            {/if}

            <!-- Suggestions -->
            <div class="mt-4">
                <div class="flex items-center justify-between mb-2">
                    <label class="block text-[10px] font-black text-neutral-600 uppercase tracking-wider">
                        Suggestions
                    </label>
                    <span class="text-[10px] font-semibold text-neutral-400">
                        Cliquez pour ajouter
                    </span>
                </div>
                <div class="flex flex-wrap gap-1.5">
                    {#each suggestions as suggestion}
                        {@const added = isAlreadyAdded(suggestion.name)}
                        <button
                            type="button"
                            on:click={() => addSuggestion(suggestion)}
                            disabled={added}
                            class={`inline-flex items-center gap-1.5 px-2.5 py-1.5 rounded-lg text-xs font-bold transition-all ${
                                added
                                    ? 'bg-neutral-100 text-neutral-400 border-2 border-neutral-100 cursor-not-allowed'
                                    : 'bg-white text-neutral-700 border-2 border-neutral-200 hover:bg-purple-50 hover:border-purple-300 hover:text-purple-700'
                            }`}
                        >
                            <Icon
                                icon={added ? 'mdi:check' : suggestion.icon}
                                class={`w-3.5 h-3.5 ${added ? 'text-emerald-500' : 'text-purple-600'}`}
                            />
                            {suggestion.name}
                        </button>
                    {/each}
                </div>
            </div>

            <!-- Ajout personnalisé -->
            <div class="mt-5 pt-4 border-t-2 border-neutral-100">
                <label class="block text-[10px] font-black text-neutral-600 uppercase tracking-wider mb-2">
                    Autre loisir
                </label>
                <div class="flex gap-2">
                    <input
                        type="text"
                        bind:value={newHobby}
                        on:keydown={handleKeydown}
                        placeholder="Ex: Escalade, Astronomie, Bénévolat..."
                        class="flex-1 px-3 py-2 rounded-lg border-2 border-neutral-200 bg-white text-sm font-medium text-black placeholder:text-neutral-400 focus:outline-none focus:border-purple-400 focus:ring-2 focus:ring-purple-100 transition-all"
                    />
                    <button
                        type="button"
                        on:click={addCustomHobby}
                        disabled={!newHobby.trim()}
                        class="inline-flex items-center gap-1 px-4 py-2 rounded-lg bg-black text-white hover:bg-purple-600 disabled:bg-neutral-300 disabled:cursor-not-allowed transition-all text-xs font-black uppercase tracking-wider shrink-0"
                        aria-label="Ajouter le loisir"
                    >
                        <Icon icon="mdi:plus" class="w-4 h-4" />
                        <span class="hidden sm:inline">Ajouter</span>
                    </button>
                </div>
                <p class="mt-1.5 text-[10px] text-neutral-400 italic">
                    Les loisirs personnalisés s'afficheront sans icône dans l'aperçu.
                </p>
            </div>
        </div>
    {/if}
</div>