<script lang="ts">
	import { onMount } from 'svelte';
	import Fa from 'svelte-fa';
	import { faGithub, faLinkedin, faInstagram } from '@fortawesome/free-brands-svg-icons';
	import { faEnvelope } from '@fortawesome/free-solid-svg-icons';

	let activeSection = $state('about');
	
	onMount(() => {
		const sections = document.querySelectorAll('section');
		
		const handleScroll = () => {
			let current = 'about';
			sections.forEach((section) => {
				const sectionTop = section.offsetTop;
				if (window.scrollY >= sectionTop - 550) {
					const id = section.getAttribute('id');
					if (id) current = id;
				}
			});
			activeSection = current;
		};

		window.addEventListener('scroll', handleScroll);
		handleScroll();
		
		return () => {
			window.removeEventListener('scroll', handleScroll);
		};
	});
</script>

<nav class="drop-shadow-lg shadow-lg w-14 fixed h-screen py-10 flex flex-col justify-between transition-all z-40 {activeSection === 'contact' ? 'bg-sidebar-yellow' : 'bg-sidebar-black'}">
	<div
		class="text-lg
		font-inter font-light
		grid grid-flow-col
		gap-x-4
		rotate-90
		transform-gpu
		list-link
	"
	>
		<a href="#about" class:active={activeSection === 'about'}>about</a>
		<a href="#works" class:active={activeSection === 'works'}>works</a>
		<a href="#contact" class:active={activeSection === 'contact'}>contact</a>
	</div>

	<div class="text-lg grid grid-flow-row justify-center gap-y-3 social-media">
		<a href="https://github.com/achmadawdi"><Fa icon={faGithub} /></a>
		<a href="https://www.linkedin.com/in/achmad-awdi-033aa51a0/"><Fa icon={faLinkedin} /></a>
		<a href="https://www.instagram.com/achmad_awdi/"><Fa icon={faInstagram} /></a>
		<a href="mailto:achmadawdi99@gmail.com"><Fa icon={faEnvelope} /></a>
	</div>
</nav>
