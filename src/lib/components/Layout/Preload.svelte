<script lang="ts">
	import gsap from 'gsap';
	import { onMount } from 'svelte';
	
	let root: HTMLElement;

	onMount(() => {
		gsap.to(".preload div", {
			width: 0,
			stagger: 0.2,
			delay: 0.5,
			duration: 1,
			ease: "power2.inOut",
			onComplete: () => {
				if (root && root.parentNode) {
					root.remove();
				}
			}
		});
	});
</script>

<div bind:this={root} class="preload z-50 fixed inset-0 grid grid-rows-3 bg-transparent pointer-events-none">
	<div class="bg-black w-full h-full"></div>
	<div class="bg-black w-full h-full"></div>
	<div class="bg-black w-full h-full"></div>
</div>
