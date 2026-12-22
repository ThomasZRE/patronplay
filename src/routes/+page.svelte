<script lang='ts'>
    import "../app.css";
	import type { PageProps } from './$types';
	import WorkInProgress from './WorkInProgress.svelte';
    import ServiceCard from "$lib/components/ServiceCard.svelte";
    import { prioritizeServices } from '$lib/servicePriority';
    import fbck_img from '$lib/static/img/background-popcorn.jpg';

    /*
    import prime_img from '$lib/static/img/primevideo_hw.jpeg';
    import disney_premium from '$lib/static/img/disney_premium_hw.jpeg';
    import disney_estandar from '$lib/static/img/disney_estandar_hw.jpeg';
    import spotify_img from '$lib/static/img/spotify_hw.jpeg';
    import hbo_img from '$lib/static/img/hbomax_hw.jpeg';
    import vix_img from '$lib/static/img/vix_hw.jpeg';
    import paramount_img from '$lib/static/img/paramount_hw.jpeg';
    import crunchyroll_img from '$lib/static/img/crunchyroll_hw.jpeg';
    import chatgpt_img from '$lib/static/img/chatgpt_hw.jpeg';
    import dgo_img from '$lib/static/img/dgo_hw.jpeg';
    import capcut_img from '$lib/static/img/capcut_hw.jpeg';
    import youtube_img from '$lib/static/img/yt_premium_hw.jpeg';
    import viki_img from '$lib/static/img/viki_hw.jpeg';
    import plex_img from '$lib/static/img/plex_hw.jpeg';
    import mubi_img from '$lib/static/img/mubi_hw.jpeg';
    import iptv_img from '$lib/static/img/iptv_hw.jpeg';
    import gemini_img from '$lib/static/img/gem_pro_hw.jpeg'
    import edye_img from '$lib/static/img/edye_hw.jpeg';
    import deezer_img from '$lib/static/img/deezer_hw.jpeg';
    import canva_img from '$lib/static/img/canva_hw.jpeg';
    import apple_img from '$lib/static/img/appletv_hw.jpeg';
    */



    import { Heading } from 'flowbite-svelte';

    let { data }: PageProps = $props();


    // Image dictionary
    /*
    let img: Record<string, string> = {
        'Netflix': fbck_img, 
        'Disney Premium': disney_premium,
        'Prime Video': prime_img,  
        'Spotify': spotify_img,
        'Disney Estándar': disney_estandar,
        'Hbo Max': hbo_img,
        'Vix': vix_img,
        'Paramount': paramount_img,
        'Crunchyroll': crunchyroll_img,
        'ChatGPT Plus': chatgpt_img,
        'DIRECTV GO': dgo_img,
        'Capcut Pro': capcut_img,
        // Nuevas
        'Youtube Premium': youtube_img,
        'Viki Rakuten': viki_img,
        'Plex': plex_img,
        'Mubi': mubi_img,
        'IPTV': iptv_img,
        'Gemini Pro': gemini_img,
        'Edye': edye_img,
        'Deezer': deezer_img,
        'Canva Pro': canva_img,
        'Apple TV': apple_img
    };
    */

    const por_chat = [
        'Canva Pro',
        'ChatGPT Plus',
        'Gemini Pro',
        'YouTube Premium',
        'Edye',
        'IPTV',
        'DIRECTV GO',
        'Deezer',
        'Plex',
        'CapCut Pro'
     ]

    let { user } = data;

    const FALLBACK_SERVICE_IMAGE = fbck_img;

    type ServiceImageRef = { url?: string | null } | string | null | undefined;

    /**
     * CMS image (services.image.url) when available, otherwise the bundled static
     * image, otherwise the not-yet-defined fallback path.
     *
     * `data.payloadServer` is the REST base ("http://host/api") while Media.url
     * already starts with "/api/media/file/...", so only the origin is prefixed
     * to avoid producing "/api/api/...".
     */
    function resolveServiceImage(service: unknown): string {
        const doc = (service ?? {}) as { service?: string; image?: ServiceImageRef };
        const image = doc.image;

        if (image && typeof image === 'object' && image.url) {
            // Absolute URLs (Payload serverURL configured) are used untouched.
            if (/^https?:\/\//.test(image.url)) return image.url;

            const origin = (data.payloadServer ?? '').replace(/\/api\/?$/, '');
            return `${origin}${image.url}`;
        }

        return /*img[doc.service ?? ''] ??*/ FALLBACK_SERVICE_IMAGE;
    }


    // Derived user role, gives client if no role found
    let userRole: 'client' | 'distributor' = 
        user?.roles?.includes('distributor') ? 'distributor' : 'client';

    // Typechecks tokens as number
    let userBalance = $state(Number(user?.tokens ?? 0));

    // Show these services first, in this order (matched case-insensitively)
    const SHOW_FIRST = ['ChatGPT Plus', 'Gemini Pro', 'Canva Pro']; //'CapCut Pro', 'Canva Pro'];

    // Prioritized copy of the CMS docs; anything not in SHOW_FIRST keeps its createdAt order
    let services = $derived(prioritizeServices(data.collection?.docs ?? [], SHOW_FIRST));

    const sections = $derived([
        {
            title: 'Entrega automática',
            items: services.filter((service) => !por_chat.includes(service.service))
        },
        {
            title: 'Entrega por chat',
            items: services.filter((service) => por_chat.includes(service.service))
        }
    ]);
    
    
</script>


<!-- Only users allowed to see prices for now -->
{#if user}
    <div class="text-center mt-4">
        <Heading tag="h1" class="mb-4 text-4xl font-extrabold lg:text-6xl text-white!">Servicios de Streaming</Heading>
        <p class="mb-2 text-lg lg:text-xl text-gray-300! m-0">Donde encuentras las mejores cuentas. Entrega inmediata</p>
        <p class="mb-5 text-base text-white">Feliz navidad y próspero <span class="rainbow">año nuevo!</span>🎄</p>
    </div>
    
    <div class="space-y-12">
        {#each sections as section (section.title)}
            <section class="px-4 lg:mx-[5rem]">
                <p class="mb-2 text-left text-white font-bold">{section.title}</p>
                <div class="cards md:gap-x-20! lg:gap-x-30!">
                    {#each section.items as service (service.id)}
                        <ServiceCard
                            userBalance={userBalance ?? 0}
                            img={resolveServiceImage(service)}
                            name={service.service}
                            price={Number(service.price?.[userRole]) ?? 0}
                            userId={String(user.id)}
                            serviceId={String(service.id)}
                            stock={Number(service.stock ?? 0)}
                            description={service.description ?? ''}
                            visiting={false}
                            por_chat={por_chat.includes(service.service)}
                        />
                    {/each}
                </div>
            </section>
        {/each}
    </div>
{:else}
    <h1 class="text-center mt-4 font-extrabold lg:text-4xl">!Hola! ¿quieres darle Play ▶️ a tu entretenimiento?</h1>
    <WorkInProgress />
{/if}


<style>
    .cards {
        display: grid;
        gap: 2rem;
        grid-template-columns:
            repeat(auto-fit, minmax(150px, 1fr));
    }

    /* Rainbow effect: paint a gradient behind the text and clip it to the glyphs */
    .rainbow {
        color: #f34f8c; /* fallback when background-clip: text is unsupported */
    }

    @supports ((-webkit-background-clip: text) or (background-clip: text)) {
        .rainbow {
            background-image: linear-gradient(
                90deg,
                #ff0040,
                #ff8a00,
                #ffe600,
                #33ff57,
                #00c2ff,
                #7a5cff,
                #ff00c8,
                #ff0040
            );
            background-size: 200% auto;
            background-clip: text;
            -webkit-background-clip: text;
            color: transparent;
            -webkit-text-fill-color: transparent;
            animation: rainbow-shift 4s linear infinite;
        }
    }

    @keyframes rainbow-shift {
        to {
            background-position: 200% center;
        }
    }

    @media (prefers-reduced-motion: reduce) {
        .rainbow {
            animation: none;
        }
    }
</style>
