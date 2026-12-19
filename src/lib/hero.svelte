<!-- <script>
    import { reveal } from "./animations/reveal";
    import { observeSection } from '$lib/actions/observeSection';
    import {base} from '$app/paths';
</script>

<section use:observeSection use:reveal class="py-section-gap grid md:grid-cols-12 gap-gutter items-center font-sans" id="hero">
    <div use:reveal class="md:col-span-5 order-2 md:order-1">
        <div use:reveal class="aspect-3/4 overflow-hidden border border-border-subtle">
            <img alt="Aditi Kathalay" class="w-full h-full object-cover grayscale hover:grayscale-0 transition-all duration-500" src="Aditi_2.JPG"/>
        </div>
    </div>
    <div use:reveal class="md:col-span-6 order-1 md:order-2">
        <h1 class="font-display-xl text-display-xl md:text-[56px] mb-4">Aditi Kathalay</h1>
        <h2 class="font-headline-lg text-headline-lg text-primary mb-8">AI Engineer &amp; GenAI Developer</h2>
        <p class="font-body-lg text-body-lg mb-12 text-on-surface-variant leading-relaxed">
                What if the things we spend hours doing could be done in seconds? That’s the kind of problem I like solving. 
                
                <br/>
                
                What I enjoy most is seeing something I built go from an idea to a real product that genuinely makes someone’s work easier.
                
                <br/><br/> 
                <b>Build something useful. See it create value. Repeat.</b> </p>

        <div use:reveal class="flex flex-wrap gap-4">
            <a class="bg-primary text-on-primary px-8 py-3 font-label-md text-label-md hover:bg-[#004a80] transition-transform duration-200 hover:scale-[1.02] active:scale-[0.98]" href="#projects">
                        View Projects
                    </a>
            
            <a target = "_blank" href="{base}/cv" class="border-2 border-text-main px-8 py-3 font-label-md text-label-md hover:bg-surface-container-high transition-transform duration-200 hover:scale-[1.02] active:scale-[0.98]">
                        Download CV
                    </a>
        </div>
        <div use:reveal class="mt-8 flex gap-6 items-center">
            <a target="_blank" class="flex items-center gap-2 hover:text-primary transition-all duration-200 hover:-translate-y-0.5 font-label-md" href="https://github.com/AditiKathalay/">
                <span class="material-symbols-outlined">code</span> GitHub
            </a>
            <a target="_blank" class="flex items-center gap-2 hover:text-primary transition-all duration-200 hover:-translate-y-0.5 font-label-md" href="https://www.linkedin.com/in/aditi-kathalay/">
                <span class="material-symbols-outlined">work</span> LinkedIn
            </a>
        </div>
    </div>
</section> -->


<script>
    import { reveal } from "./animations/reveal";
    import { observeSection } from '$lib/actions/observeSection';
    import { base } from '$app/paths';
</script>

<section
    use:observeSection
    use:reveal
    class="min-h-[calc(100svh-80px)] py-8 md:py-10 flex flex-col font-sans"
    id="hero"
>

    <!-- TOP 70% : INTRODUCTION -->
    <div class="flex-[7] grid grid-cols-1 md:grid-cols-12 gap-6 md:gap-10 items-center min-h-0">

        <!-- Portrait -->
        <div use:reveal class="md:col-span-5 h-full max-h-[430px]">
            <div class="aspect-[3/4] h-full max-h-[430px] overflow-hidden border border-border-subtle">
                <img
                    alt="Aditi Kathalay"
                    class="w-full h-full object-cover transition-transform duration-500 hover:scale-[1.02]"
                    src="Aditi_2.JPG"
                />
            </div>
        </div>

        <!-- Introduction -->
        <div use:reveal class="md:col-span-7 flex flex-col justify-center">

            

            <!-- <h1 class="font-display-xl text-display-xl md:text-[56px] mb-4">
                Aditi Kathalay
            </h1> -->

            <!-- <h2 class="font-headline-lg text-primary mb-6">
                AI Engineer &amp; GenAI Developer
            </h2> -->
            
            <p class="font-label-sm text-primary uppercase tracking-widest mb-3">
                AI Product Builder · AI Engineer  
            </p>

            <p class="font-body-lg text-on-surface-variant leading-relaxed mb-5">
                What if the things we spend hours doing could be done in seconds?
                That's the kind of problem I like solving.
            </p>

            <!-- <p class="font-body-lg text-on-surface-variant leading-relaxed mb-7">
                What I enjoy most is seeing something I built go from an idea
                to a real product that genuinely makes someone's work easier.
            </p> -->

            <!-- <p class="font-label-md font-bold mb-7">
                Build something useful. See it create value. Repeat.
            </p> -->

            <p class="font-label-md font-bold mb-7 text-primary">
                Build something useful. See it create value. Repeat.
            </p>

            <div class="flex flex-wrap gap-4">
                <a
                    href="#projects"
                    class="bg-primary text-on-primary px-8 py-3 font-label-md hover:bg-[#004a80] transition-all"
                >
                    View Projects
                </a>

                <a
                    target="_blank"
                    href="{base}/cv"
                    class="border-2 border-text-main px-8 py-3 font-label-md hover:bg-surface-container-high transition-all"
                >
                    Download CV
                </a>
            </div>

            <div class="mt-7 flex gap-6 items-center">
                <a
                    target="_blank"
                    class="flex items-center gap-2 hover:text-primary font-label-md"
                    href="https://github.com/AditiKathalay/"
                >
                    <span class="material-symbols-outlined">code</span>
                    GitHub
                </a>

                <a
                    target="_blank"
                    class="flex items-center gap-2 hover:text-primary font-label-md"
                    href="https://www.linkedin.com/in/aditi-kathalay/"
                >
                    <span class="material-symbols-outlined">work</span>
                    LinkedIn
                </a>
            </div>
        </div>
    </div>


    <!-- BOTTOM 30% : PROJECT IMPACT STRIP -->
    <div use:reveal class="flex-[3] mt-8 md:mt-10 border-t border-border-subtle pt-6">

        <div class="flex items-center justify-between mb-5">
            <p class="font-label-sm uppercase tracking-widest text-on-surface-variant">
                Selected Impact at L&T Financial Services
            </p>
            <p class="font-label-sm text-on-surface-variant">
                Building AI. Delivering outcomes.
            </p>
        </div>

        <div class="grid grid-cols-2 md:grid-cols-4 gap-6">

            <!-- HELIOS
            <div class="border-l-2 border-primary pl-4">
                <p class="font-display-xl text-primary text-4xl font-bold">
                    70%
                </p>
                <p class="font-label-md font-bold mt-1">
                    Credit TAT Reduction
                </p>
                <p class="font-body-sm text-on-surface-variant mt-1">
                    HELIOS 
                </p>
            </div> -->

            <!-- HELIOS -->
            <div class="border-l-2 border-primary pl-4">
                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <p class="font-display-xl text-primary text-4xl font-bold">
                            70%
                        </p>
                        <p class="font-label-md font-bold mt-1">
                            Credit TAT Reduction
                        </p>
                    </div>

                    <div>
                        <p class="font-display-xl text-primary text-4xl font-bold">
                            100%
                        </p>
                        <p class="font-label-md font-bold mt-1">
                            Adoption
                        </p>
                    </div>
                </div>

                <p class="font-body-sm text-on-surface-variant mt-2">
                    PROJECT HELIOS
                </p>
            </div>

            <!-- HELIOS CAM -->
            <div class="border-l-2 border-border-subtle pl-4">
                <p class="font-display-xl text-primary text-4xl font-bold">
                    3-in-1
                </p>
                <p class="font-label-md font-bold mt-1">
                    Unified AI Underwriting
                </p>
                <p class="font-body-sm text-on-surface-variant mt-1">
                    HELIOS CAM · Bureau + Dedupe + GST
                </p>
            </div>

            <!-- CROSS SELL -->
            <div class="border-l-2 border-border-subtle pl-4">
                <p class="font-display-xl text-primary text-4xl font-bold">
                    ML → MLAP
                </p>
                <p class="font-label-md font-bold mt-1">
                    Cross-Sell Intelligence
                </p>
                <p class="font-body-sm text-on-surface-variant mt-1">
                    Property + Geospatial AI
                </p>
            </div>

            <!-- LIFESTYLE INDEX -->
            <div class="border-l-2 border-border-subtle pl-4">
                <p class="font-display-xl text-primary text-4xl font-bold">
                    Lifestyle Index Rating
                </p>
                <p class="font-label-md font-bold mt-1">
                    PRESENTED AT RAISE '24
                </p>
                <p class="font-body-sm text-on-surface-variant mt-1">
                    AI-powered Housing Assessment
                </p>
            </div>

        </div>
    </div>

</section>
