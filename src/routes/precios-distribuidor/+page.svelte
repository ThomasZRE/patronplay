<script lang='ts'>
    import "../../app.css";
	import type { PageProps } from '../$types';
	//import WorkInProgress from './WorkInProgress.svelte';
    import ServiceCard from "$lib/components/ServiceCard.svelte";

    // Importing static images
    import fbck_img from '$lib/static/img/background-popcorn.jpg';
    import netflixImg from '$lib/static/img/netflix_hw.jpeg';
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
    

    import { Heading } from 'flowbite-svelte';

    let { data }: PageProps = $props();


    // Image dictionary
    let img: Record<string, string> = {
        'Netflix': netflixImg, 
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

    const por_chat = [
        'Canva Pro',
        'ChatGPT Plus',
        'Gemini Pro',
        'Youtube Premium',
        'Edye',
        'IPTV',
        'DIRECTV GO',
        'Deezer',
        'Plex'
     ]

    // Safety check for services
    let services  = data.collection?.docs ?? [];
    //services = services.filter(service => service?.service !== 'DIRECTV GO');

    let sections = $derived([
        {
            title: 'Entrega automática',
            items: services.filter((service) => !por_chat.includes(service.service))
        },
        {
            title: 'Entrega por chat',
            items: services.filter((service) => por_chat.includes(service.service))
        }
    ]);

    let { user } = data;

    const FALLBACK_SERVICE_IMAGE = fbck_img;

    type ServiceImageRef = { url?: string | null } | string | null | undefined;

    /*
     `data.payloadServer` is the REST base ("http://host/api") while Media.url
     already starts with "/api/media/file/...", so only the origin is prefixed
     to avoid producing "/api/api/...".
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
    let userBalance = (Number(user?.tokens ?? 0));

    const visiting = user ? false : true;

    // dummy comment

    //$inspect(data);
    //console.log(data)

</script>


<div class="text-center mt-4">
    <Heading tag="h1" class="mb-4 text-4xl font-extrabold lg:text-6xl text-white!">Servicios de Streaming</Heading>
    <h class="mb-2 lg:text-2xl text-gray-300! m-0">Donde encuentras las mejores cuentas. Entrega inmediata</h>
    <p class="mb-4 text-base text-white">Feilz navidad y próspero <span class="rainbow">año nuevo!</span>🎄</p>
</div>

<!-- grid grid-cols-3 gap-5  sm:px-10 md:px-20 py-10   sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6 -->
<div class="space-y-6">
    {#each sections as section (section.title)}
        <section class="px-4 lg:mx-[5rem]">
            <div class="tab-panel">
                <div class="tab-header">
                    <p class="text-xl tab-title">{section.title}</p>
                    <div class="tab-line"></div>
                </div>
                <div class="cards md:gap-x-20! lg:gap-x-30!">
                    {#each section.items as service (service.id)}
                        <ServiceCard
                            userBalance={userBalance ?? NaN}
                            img={resolveServiceImage(service)}
                            name={service.service}
                            price={Number(service.price?.[userRole]) ?? 0}
                            userId={String(user?.id || null)}
                            serviceId={String(service.id)}
                            stock={Number(service.stock ?? 0)}
                            description={service.description ?? ''}
                            visiting={visiting}
                            por_chat={por_chat.includes(service.service)}
                        />
                    {/each}
                </div>
            </div>
        </section>
    {/each}
</div>

<style>
    /* Tab-style section: title sits on top of the panel border like an explorer tab */
    .tab-panel {
        position: relative;
        /*border-left: 1px solid rgba(255, 255, 255, 0.08);*/
        border-bottom: 3px solid rgba(255, 255, 255, 0.08);
        border-radius: 0 0 0 6px;
        padding: 0 1rem 1rem;
        background: transparent;
    }

    .tab-header {
        display: flex;
        align-items: flex-end;
        margin: 0 -1rem;
    }

    .tab-title {
        padding: 0.35rem 0.9rem;
        margin: 0;
        border: 3px solid rgba(255, 255, 255, 0.08);
        border-bottom: none;
        border-radius: 6px 6px 0 0;
        box-shadow: inset 0 2px 0 rgba(214, 138, 90, 0.55);
        text-align: left;
        color: #fff;
        font-weight: 700;
        background: transparent;
    }

    .tab-line {
        flex: 1;
        height: 0;
        border-bottom: 3px solid rgba(255, 255, 255, 0.08);
    }

    .cards {
        padding-top: 1.25rem;
        display: grid;
        gap: 2rem;
        grid-template-columns:
            repeat(auto-fit, minmax(150px, 1fr));
        /*
        margin-left: 5rem;
        margin-right: 5rem;
        */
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
