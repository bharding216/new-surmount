<svelte:head>
	<title>About Brandon Harding | Freelance Web Developer San Antonio TX</title>
	<meta name="description" content="Meet Brandon Harding — freelance web developer and custom software engineer in San Antonio, TX. Specializing in web apps, mobile apps, dashboards, and business automation for small businesses." />
	<link rel="canonical" href="https://getsurmount.com/about" />
	<meta property="og:title" content="About Brandon Harding | Freelance Web Developer San Antonio TX" />
	<meta property="og:description" content="Meet Brandon Harding — freelance web developer and custom software engineer in San Antonio, TX. Specializing in web apps, mobile apps, and business automation." />
	<meta property="og:url" content="https://getsurmount.com/about" />
	<meta property="og:type" content="profile" />
	<meta property="og:site_name" content="Surmount Web Services" />
	<meta name="twitter:card" content="summary" />
	<meta name="twitter:title" content="About Brandon Harding | Freelance Web Developer San Antonio TX" />
	<meta name="twitter:description" content="Meet Brandon Harding — freelance web developer and custom software engineer in San Antonio, TX." />
	{@html `<script type="application/ld+json">${JSON.stringify({
		"@context": "https://schema.org",
		"@type": "Person",
		"name": "Brandon Harding",
		"jobTitle": "Full-Stack Developer & Founder",
		"worksFor": {
			"@type": "Organization",
			"name": "Surmount Web Services",
			"url": "https://getsurmount.com"
		},
		"url": "https://getsurmount.com/about",
		"address": {
			"@type": "PostalAddress",
			"addressLocality": "San Antonio",
			"addressRegion": "TX",
			"addressCountry": "US"
		},
		"knowsAbout": ["Web Development", "Mobile App Development", "Custom Software", "Business Automation", "SEO", "SaaS Development", "AI Integration", "AI Automation", "Machine Learning Integration"]
	})}</script>`}
</svelte:head>

<script>
	import headshot from '$lib/images/headshot.png';
</script>

<div class="container">

    <div class="py-5">
        <div class="row mb-3 justify-content-center">
            <div class="col-12 col-md-6 align-items-center d-flex">
                <div class="text-center">
                    <h1 class="pb-5">Hi there!</h1>

                    <p>
                        I'm Brandon, and <a href="/">Surmount</a> is my custom software development business. 
                        I work directly with business owners and founders to build software solutions that streamline operations,
                        automate workflows, and replace manual processes with efficient systems.
                    </p>

                    <p>
                        I'm a full-stack developer specializing in <a href="/services/web-development">custom web applications</a>, <a href="/services/mobile-apps">mobile apps</a> (iOS & Android), 
                        internal tools, dashboards, and automation systems. I also help businesses <a href="/services/ai-integration">integrate AI</a> into their existing workflows — from document processing and customer communication to data analysis and smart automation. I've built SaaS platforms serving 400+ users, 
                        real-time bidding systems, and data pipelines that transform how businesses operate. Check out my <a href="/portfolio">portfolio</a> to see examples.
                    </p>

                    <a href="/contact">
                        <button type="button" class="btn btn-primary">Get a Free Software Assessment</button>
                    </a>
                    <p class="mt-3"><a href="https://calendly.com/brandon-surmount/intro-call" target="_blank" rel="noopener noreferrer">Or book a call</a></p>  
                </div>
            </div>

            <div class="col-12 col-md-6 align-items-center d-flex justify-content-center">
                <img src='{headshot}' class="image-size headshot" alt="Headshot for Brandon Harding, owner of Surmount Web Services LLC.">
            </div>

        </div>
    </div>




    <div class="py-5">

        <div class="row mb-5 text-center">
            <h1>Our Expertise</h1>
        </div>

        <div class="pb-5">
            <div class="row mb-3 px-5 px-sm-0">
                <div class="col-12 col-lg-6 justify-content-center mb-4 expertise-col">
                    <div class="text-center expertise-content">
                        <h4 class="mb-4 mt-3"><a href="/services/web-development">Custom Web Applications</a></h4>
                        <i class="fa-solid fa-laptop-code fa-2x"></i>
                        <p class="mt-4">
                            Full-stack web applications built from scratch to handle your unique business workflows, 
                            user management, and data processing needs.
                        </p>
                    </div>
                </div>

                <div class="col-12 col-lg-6 justify-content-center mb-4 expertise-col">
                    <div class="text-center expertise-content">
                        <h4 class="mb-4 mt-3"><a href="/services/mobile-apps">Mobile Applications</a></h4>
                        <i class="fa-solid fa-mobile-screen-button fa-2x"></i>
                        <p class="mt-4">
                            Native iOS and Android mobile applications that extend your business capabilities, 
                            reach customers on the go, and provide seamless mobile experiences.
                        </p>

                    </div>
                </div>

                <div class="col-12 col-lg-6 justify-content-center mb-4 expertise-col">
                    <div class="text-center expertise-content">
                        <h4 class="mb-4 mt-3">Internal Tools & Dashboards</h4>
                        <i class="fa-solid fa-database fa-2x"></i>
                        <p class="mt-4">
                            Custom internal tools, reporting dashboards, and data visualization systems that give you 
                            real-time visibility into your business operations.
                        </p>

                    </div>
                </div>

                <div class="col-12 col-lg-6 justify-content-center mb-4 expertise-col">
                    <div class="text-center expertise-content">
                        <h4 class="mb-4 mt-3">Workflow Automation</h4>
                        <i class="fa-solid fa-arrows-rotate fa-2x"></i>
                        <p class="mt-4">Automate repetitive tasks, integrate systems, and build data pipelines that eliminate manual work and reduce errors.</p>                    
                    </div>
                </div>

                <div class="col-12 col-lg-6 justify-content-center mb-4 expertise-col">
                    <div class="text-center expertise-content">
                        <h4 class="mb-4 mt-3">APIs & Integrations</h4>
                        <i class="fa-solid fa-plug fa-2x"></i>
                        <p class="mt-4">Custom APIs and system integrations that connect your tools and enable seamless data flow between platforms.</p>
                    </div>
                </div>

                <div class="col-12 col-lg-6 justify-content-center mb-4 expertise-col">
                    <div class="text-center expertise-content">
                        <h4 class="mb-4 mt-3">MVP Development</h4>
                        <i class="fa-solid fa-lightbulb fa-2x"></i>
                        <p class="mt-4">
                            Get your startup idea to market quickly with a minimum viable product that validates your concept 
                            and attracts early users.
                        </p>

                    </div>
                </div>

                <div class="col-12 col-lg-6 justify-content-center mb-4 expertise-col">
                    <div class="text-center expertise-content">
                        <h4 class="mb-4 mt-3">Production & Monitoring</h4>
                        <i class="fa-solid fa-server fa-2x"></i>
                        <p class="mt-4">Deploy, host, and monitor your applications with reliable infrastructure and monitoring tools that ensure uptime.</p>                    
                    </div>
                </div>

                <div class="col-12 col-lg-6 justify-content-center mb-4 expertise-col">
                    <div class="text-center expertise-content">
                        <h4 class="mb-4 mt-3"><a href="/services/website-maintenance">Technical Support & Maintenance</a></h4>
                        <i class="fa-solid fa-wrench fa-2x"></i>
                        <p class="mt-4">Ongoing support, maintenance, and updates to keep your applications running smoothly and adapt to changing business needs.</p>                    
                    </div>
                </div>

                <div class="col-12 col-lg-6 justify-content-center mb-4 expertise-col">
                    <div class="text-center expertise-content">
                        <h4 class="mb-4 mt-3"><a href="/services/ai-integration">AI Integration</a></h4>
                        <i class="fa-solid fa-robot fa-2x"></i>
                        <p class="mt-4">Integrate AI tools like ChatGPT, Claude, and custom models into your business workflows to automate document processing, customer communication, and data analysis.</p>
                    </div>
                </div>
            </div>


        </div>

        <div class="row mb-5 text-center">
            <div class="col-12">
                <h3 class="mb-4">Have a process that is costing you time and money?</h3>
                <p class="mb-4">Tell us what you are doing today. We'll tell you whether custom software is worth building. See our <a href="/portfolio">work</a> or <a href="/pricing">pricing</a> first if you prefer.</p>
                <a href="/contact">
                    <button type="button" class="btn btn-primary">Get a Free Software Assessment</button>
                </a>  
            </div>
        </div>


    </div>
</div>

<style>

	@media (max-width: 768px) {
		.headshot {
			padding: 50px;
		}

	}

	@media (min-width: 769px) {
		.headshot {
			height : 400px;
			width: auto;
		}

	}
	
	i {
		font-size: 20px;
	}

	.expertise-col {
		padding: 0px 25px;

	}

	.expertise-content {
		padding: 20px;
		background-color: var(--light-green); 
		border-radius: 20px; 
		height: 100%;
		border: 1px solid black;
		box-shadow: 0px 4px 8px 0px rgba(0,0,0,0.2);
	}
</style>