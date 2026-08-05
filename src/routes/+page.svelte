<script>
	import '../assets/global-styles.css';

	import {base} from '$app/paths';
	import TitleStandard from '$lib/TitleStandard.svelte';
	import Logo from '$lib/LogoTop.svelte';
	import ImageSingle from '$lib/ImageSingle.svelte';
    //import Password from '$lib/Password.svelte';
    //import ScrollyImages from "$lib/ScrollyImages.svelte";

    const timelineEvents = [
        {
            date: "February 2025",
            title: "US Announces 25% Tariffs with 30-Day Mexico Delay",
            description: "The U.S., under the International Emergency Economic Powers Act (IEEPA), announces a blanket 25% tariff on all imported goods not covered by the USMCA due to 'fentanyl' and 'migration'. Mexico secures a temporary 30-day delay to allow room for bilateral negotiations.",
            url: "https://www.bbc.com/news/articles/c87d5rlee52o"
        },
        {
            date: "March 4, 2025",
            title: "Mexico Delays Planned Counter-Tariffs",
            description: "The U.S. 30 day tariff delay ends. Mexico outlines a framework for retaliatory counter-tariffs but halts implementation to continue diplomatic talks with Washington.",
            url: "https://www.dlapiper.com/en-ca/insights/publications/2025/03/president-trump-implements-tariffs-on-goods-imported-from-mexico-canada-china"
        },
        {
            date: "March 2025",
            title: "Sectoral Steel, Aluminium, and Automobile Tariffs",
            description: "The U.S. introduces 25% sectoral tariffs under section 232 of the Trade Expansion Act of 1962.",
            url: "https://www.chrobinson.com/en-us/resources/insights-and-advisories/trade-tariff-insights/tariff-timeline/"
        },
        {
            date: "April 3, 2025",
            title: "US Modifies Car and Baseline Tariffs",
            description: "The U.S. shifts strategy, implementing a 10% baseline tariff while exempting Mexico from it.",
            url: "https://edition.cnn.com/2025/04/03/americas/mexico-praises-preferential-us-tariffs-treatment-latam-intl"
        },
        {
            date: "April 9, 2025",
            title: "White House Denies Tariff Pause and Targets Energy",
            description: "The White House pauses global tariffs on many countries for a 90-day period, excluding CUSMA (Canada-United States-Mexico Agreement) partners. The U.S. enforces a 25% tariff on non-CUSMA goods alongside a 10% tariff on Mexican energy and potash.",
            url: "https://www.reuters.com/world/americas/us-tariffs-mexico-canada-unaffected-by-90-day-pause-white-house-official-says-2025-04-09/"
        },
        {
            date: "June 4, 2025",
            title: "US Doubles Steel and Aluminum Tariffs",
            description: "The initial 25% tariffs on steel and aluminum are doubled to 50%. Preliminary copper tariffs are introduced into the trade pipeline.",
            url: "https://www.aljazeera.com/economy/2025/6/4/donald-trumps-50-steel-and-aluminium-tariffs-take-effect"
        },
        {
            date: "July 2025",
            title: "Tomato Duties Imposed",
            description: "The U.S. formalizes a 25% 'Fentanyl Tariff' functioning as a blanket non-CUSMA duty on Mexico. On July 14, a targeted 17.09% tariff is placed specifically on Mexican tomato imports.",
            url: "https://www.cbc.ca/news/world/trump-tariffs-south-korea-1.7598259"
        },
        {
            date: "August 2025",
            title: "Copper Derivatives and De Minimis Exemptions Restricted",
            description: "A 50% tariff takes effect on August 1 for semi-finished copper products and derivatives (pipes, wires, components). On August 29, the U.S. suspends duty-free de minimis treatment for low-value import exemptions.",
            url: "https://www.whitehouse.gov/presidential-actions/2025/07/adjusting-imports-of-copper-into-the-united-states/"
        },
        {
            date: "September 29, 2025",
            title: "Softwood and Timber Tariffs Set",
            description: "The White House expands raw material restrictions, issuing a proclamation to adjust and penalize imports of timber, lumber, and their derivatives.",
            url: "https://www.whitehouse.gov/presidential-actions/2025/09/adjusting-imports-of-timber-lumber-and-their-derivative-products-into-the-united-states/"
        },
        {
            date: "October 14, 2025",
            title: "Furniture and Cabinet Tariffs Activated",
            description: "A 10% baseline tariff is applied to softwood timber and kitchen cabinets, while duties on upholstered furniture scale up sharply to between 30% and 50%.",
            url: "https://www.blakes.com/insights/us-canada-tariffs-timeline-of-key-dates-and-documents/"
        },
        {
            date: "February 12, 2026",
            title: "Mexico Imposes Tariffs on Non-Trade-Deal Nations",
            description: "Mexico imposes tariffs of up to 50% on countries with which it does not hold a free trade agreement.",
            url: "https://forbes.com.mx/china-y-mexico-mantienen-consultas-comerciales-en-pekin-tras-la-subida-de-aranceles/"
        },
        {
            date: "February 20, 2026",
            title: "Supreme Court Strikes Down Tariffs; Surcharge Replaces Them",
            description: "The U.S. Supreme Court rules that the IEEPA-backed general tariffs are unconstitutional. The White House immediately pivots, substituting a 10% temporary import surcharge for 150 days under the Section 122 of the Trade Act of 1974.",
            url: "https://www.whitehouse.gov/presidential-actions/2026/02/ending-certain-tariff-actions/"
        },
        {
            date: "April 6, 2026",
            title: "Full-Value Enforcement on Industrial Metals",
            description: "The U.S. strengthens its metal restrictions, imposing tariffs on the entire value of steel, aluminum, and copper articles, including finished downstream derivatives.",
            url: "https://www.whitehouse.gov/presidential-actions/2026/04/strengthening-actions-taken-to-adjust-imports-of-aluminum-steel-and-copper-into-the-united-states/"
        },
        {
            date: "May 2026",
            title: "EU and Mexico Finalize Free Trade Agreement",
            description: "Mexico and the European Union sign an expansive trade pact, eliminating tariffs on 99% of exchanged products.",
            url: "https://www.dw.com/es/ue-y-m%C3%A9xico-firman-pacto-comercial-que-deja-sin-arancel-a-99-de-productos-intercambiados/a-77258716"
        },
        {
            date: "July 24, 2026",
            title: "Temporary tariffs succeeded by Section 301 Tariffs",
            description: "10% tariffs on Mexican non-CUSMA compliant goods are levied as Section 122 tariffs hit their 150 day limit.",
            url: "https://www.grantthornton.com/insights/newsletters/tax/2026/hot-topics/jul-28/new-tariffs-imposed-on-countries-as-section-122-expires"
        }
    ];
</script>


<svelte:head>

	<title>Mapping tariffs | Mexico</title>

	<meta name="description" content="Examining potential local impacts on jobs and businesses across Mexico via maps and charts" />
	<meta name="author" content="Ezra Brunet Jailly">
	<!--meta rel="canonical" href="https://schoolofcities.github.io/tariffs/"-->

	<meta property="og:title" content="Mapping tariffs" />
	<meta property="og:description" content="Examining potential local impacts on jobs and businesses across Mexico via maps and charts" />
	<meta property="og:type" content="website" />
	<!--meta property="og:url" content="https://schoolofcities.github.io/tariffs/" /-->
	<!--meta property="og:image" content="https://raw.githubusercontent.com/schoolofcities/tariffs/main/static/web-card.png" /-->
	<meta property="og:locale" content="en_CA">

	<!--meta name="twitter:card" content="summary_large_image" />
	<meta name="twitter:title" content="Mapping tariffs" />
	<meta name="twitter:description" content="Examining potential local impacts on jobs and businesses across Canada via maps and charts" />
	<meta name="twitter:site" content="https://schoolofcities.github.io/tariffs/" />
	<meta name="twitter:image" content="https://raw.githubusercontent.com/schoolofcities/tariffs/main/static/web-card.png" /--> 

</svelte:head>

<main>

	<Logo logoType="Blue" backgroundColor="var(--brandWhite)"/>

	<ImageSingle
		imageURL={`${base}/images/cover_image.PNG`}
		caption=''
		//source={`${base}/images/choro_figure_updated.png`}
		maxWidth='680px'
		link='No'/>

	<TitleStandard
		title="Tariff Impacts | Mexico"
		subtitle=""
	/>

	<!--Password/-->

	<div class="text">	

		<p>
			The US administration’s imposition of tariffs on Mexico has generated a wave of uncertainty, carrying the risk of economic losses across sectors, and reduced job growth. Volatile fluctuations in tariff levels paralyze decision making around investment, commercial expansion, and supply chains. While shifting trade regimes are negotiated at a national level, their consequences manifest locally in cities. Where might the localized impact of tariffs on businesses and jobs result in the greatest precarity?
		</p>

		<p>
			Just as tariff levels have been prone to change, this work acknowledges that shifting trade policy produces effects that are constantly evolving. Trade partners and integrated-economic sectors are interrelated, and the direct effects of sectoral tariffs ripple across the supply chain, driving policymakers, business leaders, and consumers to adapt to tariffs. The direct payment of tariffs by producers are varyingly absorbed, or passed through to consumers. Reductions in demand for goods from export oriented sectors may lead to job losses and industrial relocation. These factors make estimating the realized impact of tariffs at the city level a challenge. This research explores the possible impacts of tariffs on jobs and firms across Mexico by identifying the businesses and jobs associated with exports to the U.S. market.
		</p>

		<ul>
		<li>
			<a href="./map">See the interactive mapping tool of potential direct exposure to U.S. tariffs</a> related to specific sectors (e.g. automotive, steel, copper, energy & natural resources) across Mexico at the neighbourhood level, measured by 1) businesses and 2) employment (based on place of work).
		</li>

		</ul>

		<h2>
			Background & Tariff Context
		</h2>

		<p>
			The Mexican economy is inextricably linked to that of the United States. <a href='https://wits.worldbank.org/CountryProfile/en/Country/MEX/Year/LTST/Summary' target='_blank'>World Bank</a> trade data indicates the integration between the two nations has reached historic levels:
		</p>

		<ul>
		<li>
			Export Concentration: Mexico's reliance on the U.S. market is pronounced. Approximately 79.95% of Mexican exports are destined for the United States, totaling over $474 billion (USD). No other partner, including Canada (3.01%) or China (1.55%), represents more than a fraction of this volume.
		</li>

		<li>
			Import Dynamics: While Mexico's imports are somewhat more diversified, the United States remains the primary source, accounting for 42.8% of all goods brought into the country.
		</li>
		</ul>

		<ImageSingle
		imageURL={`${base}/images/cent_figure_updated.png`}
		caption=''
		//source={`${base}/images/choro_figure_updated.png`}
		maxWidth='680px'
		link='No'/>

		<h2>
			U.S. Tariffs Imposed on Mexico, a Timeline
		</h2>

<div class="timeline-container">
    <div class="timeline-line"></div>

    {#each timelineEvents as event}
        <div class="timeline-item">
            <div class="timeline-dot"></div>
            
            <div class="timeline-content">
                <span class="event-date">{event.date}</span>
                <h3 class="event-title">
                    <a href={event.url} target="_blank" rel="noopener noreferrer">
                        {event.title}
                        <span class="link-arrow">→</span>
                    </a>
                </h3>
                <p class="event-description">{event.description}</p>
            </div>
        </div>
    {/each}
</div>

		<h3>
			Methodology
		</h3>

		<p>
			This work estimates the number of businesses and jobs directly exposed to tariffs. It connects data on where and what goods are produced across Mexico, and filters it based on the likelihood of their export to the U.S. This research represents a combined analysis of export data, the Statistical Business Register of Mexico, and geostatistical information from Mexico’s National Institute of Statistics and Geography (INEGI) and the National Statistical Directorate of Economic Units (DENUE). It matches goods subject to tariffs under the Harmonized Tariff Schedule (HS codes) with specific industries per the North American Industrial Classification System (NAICS). Each industry is weighted by state-level U.S. export dependence. The location of affected jobs and businesses to then mapped to the municipal level for all of Mexico.
		</p>

		<p>
			This project was developed from the open methodology pioneered by the School of Cities. For a complete methodological review, please see <a href="https://github.com/schoolofcities/tariffs">their GitHub page</a>.
		</p>

		<p>
			The Merchandise Trade Balance of Mexico (BCMM) tracks goods moving through national customs offices, utilizing administrative records called pedimentos (customs declarations) processed through the Automated Integrated Customs System (SAAI). It is coordinated between Mexico’s National Institute of Statistics and Geography (INEGI), the Tax Administration Service (SAT), Ministry of Economy (SE), and the Bank of Mexico (BANXICO). Commodities are classified under the Law of General Import and Export Tax Tariffs (TIGIE), which aligns with the international World Trade Organization (WTO) Harmonized System (HS). Exports are valued at Free on Board (FOB) prices, while imports use both FOB and Cost, Insurance, and Freight (CIF).
		</p>

		<p>
			The Quarterly Exports by State (ETEF) is a statistical program by INEGI that tracks the value of merchandise exports across Mexico's 32 states. By utilizing the Statistical Business Register of Mexico (RENEM) as a central hub, the program integrates data from economic censuses, manufacturing surveys, and administrative records to accurately attribute export values to the specific state where production occurred. 
		</p>

		<p>
			The National Geostatistical Framework (MGN) is the standardized system developed by INEGI to link statistical information with geographic locations in Mexico. It functions through a hierarchical division of the national territory into three primary levels: State Geostatistical Areas (AGEE), Municipal Geostatistical Areas (AGEM), and Basic Geostatistical Areas (AGEB).
		</p>

		<p>
			INEGI’s Directorio Estadístico Nacional de Unidades Económicas (DENUE) maintains Mexico’s publicly available comprehensive business directory sourced from the Statistical Business Registry of Mexico (RENEM). The directory currently lists nearly six million active economic units. 
		</p>

		<h4>
			Acknowledgements
		</h4>

		<p>
			Ezra would like to extend his sincere thanks to <a href="https://www.linkedin.com/in/luis-herrera-favela">Luis Herrera-Favela, PhD</a>, and <a href="https://www.linkedin.com/in/petr-kocourek/">Petr Kocourek</a> for their guidance and insightful advice.
		</p>

		<p>
			Ezra gratefully recognizes the work of the <a href="https://mappingtariffs.org/">School of Cities, Mapping Tariffs</a> team. Their inspirational work, and open methodology made this project possible.
		</p>

	</div>

	


</main>

<style>
    :border-box {
        box-sizing: border-box;
    }

    .timeline-container {
        position: relative;
        max-width: 800px;
        margin: 40px auto;
        padding: 0 20px;
        font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    }

    
    .timeline-line {
        position: absolute;
        left: 28px;
        top: 10px;
        bottom: 10px;
        width: 2px;
        background-color: #e2e8f0; /* Soft gray */
    }

    .timeline-item {
        position: relative;
        padding-left: 45px;
        margin-bottom: 35px;
    }

    /* Avoid extra spacing on the last item */
    .timeline-item:last-child {
        margin-bottom: 0;
    }

    
    .timeline-dot {
        position: absolute;
        left: 20px;
        top: 6px;
        width: 14px;
        height: 14px;
        border-radius: 50%;
        background-color: #ffffff;
        border: 3px solid #3bbbf6; /* Vibrant blue */
        z-index: 1;
        transition: background-color 0.2s ease;
    }

    /* Highlight the dot when hovering over the item */
    .timeline-item:hover .timeline-dot {
        background-color: #3bbbf6;
    }

    .timeline-content {
        display: flex;
        flex-direction: column;
        gap: 6px;
    }

    .event-date {
        font-size: 0.85rem;
        font-weight: 600;
        text-transform: uppercase;
        letter-spacing: 0.05em;
        color: #64748b; /* Muted slate */
    }

    .event-title {
        margin: 0;
        font-size: 1.2rem;
        font-weight: 700;
        line-height: 1.4;
    }

    .event-title a {
        color: #1e293b; /* Dark slate */
        text-decoration: none;
        display: inline-flex;
        align-items: center;
        gap: 6px;
        transition: color 0.2s ease;
    }

    .event-title a:hover {
        color: #3b82f6; /* Blue on hover */
    }

    .link-arrow {
        font-size: 1rem;
        opacity: 0;
        transform: translateX(-5px);
        transition: all 0.2s ease;
    }

    .event-title a:hover .link-arrow {
        opacity: 1;
        transform: translateX(0);
    }

    .event-description {
        margin: 0;
        font-size: 0.95rem;
        line-height: 1.6;
        color: #475569; /* Soft text color */
    }

    /* Mobile optimization */
    @media (max-width: 640px) {
        .timeline-container {
            padding: 0 10px;
        }
        .event-title {
            font-size: 1.05rem;
        }
    }
</style>