<script lang="ts">
	import { onMount } from 'svelte';
	import gsap from 'gsap';
	import Fa from 'svelte-fa';
	import { faJs, faVuejs, faReact, faCss3, faSass, faHtml5, faJava, faPhp, faNode } from '@fortawesome/free-brands-svg-icons';

	let skillsContainer: HTMLElement;
	
	onMount(() => {
		setTimeout(() => {
			scrollSkills();
		}, 1500);
	});

	function scrollSkills() {
		if (!skillsContainer) return;
		const links = gsap.utils.toArray(".skillbar", skillsContainer);
		if (!links.length) return;
		
		const tl = horizontalLoop(links, {
			repeat: -1,
			speed: 1 * 0.5,
			reversed: false,
			paddingRight: parseFloat(gsap.getProperty(links[0] as Element, "paddingRight", "px") as string),
		});

		let ts = 1;
		skillsContainer.addEventListener("mouseenter", () => {
			ts = ts == -1 ? 1 : -1;
			gsap.to(tl, { timeScale: 0, overwrite: true });
		});
		skillsContainer.addEventListener("mouseleave", () =>
			gsap.to(tl, { timeScale: ts, overwrite: true })
		);
	}

	function horizontalLoop(items: any[], config: any) {
		config = config || {};
		let tl = gsap.timeline({
			repeat: config.repeat,
			paused: config.paused,
			defaults: { ease: "none" },
			onReverseComplete: () => tl.totalTime(tl.rawTime() + tl.duration() * 100),
		}),
		length = items.length,
		startX = items[0].offsetLeft,
		times: any[] = [],
		widths: any[] = [],
		xPercents: any[] = [],
		curIndex = 0,
		pixelsPerSecond = (config.speed || 1) * 100,
		snap = config.snap === false ? (v: any) => v : gsap.utils.snap(config.snap || 1),
		totalWidth: number,
		curX: number,
		distanceToStart: number,
		distanceToLoop: number,
		item: any,
		i;
		
		gsap.set(items, {
			xPercent: (i, el) => {
				let w = (widths[i] = parseFloat(gsap.getProperty(el, "width", "px") as string));
				xPercents[i] = snap((parseFloat(gsap.getProperty(el, "x", "px") as string) / w) * 100 + gsap.getProperty(el, "xPercent"));
				return xPercents[i];
			},
		});
		gsap.set(items, { x: 0 });
		totalWidth = items[length - 1].offsetLeft + (xPercents[length - 1] / 100) * widths[length - 1] - startX + items[length - 1].offsetWidth * gsap.getProperty(items[length - 1], "scaleX") + (parseFloat(config.paddingRight) || 0);
		
		for (i = 0; i < length; i++) {
			item = items[i];
			curX = (xPercents[i] / 100) * widths[i];
			distanceToStart = item.offsetLeft + curX - startX;
			distanceToLoop = distanceToStart + widths[i] * gsap.getProperty(item, "scaleX");
			
			tl.to(item, {
				xPercent: snap(((curX - distanceToLoop) / widths[i]) * 100),
				duration: distanceToLoop / pixelsPerSecond,
			}, 0)
			.fromTo(item, {
				xPercent: snap(((curX - distanceToLoop + totalWidth) / widths[i]) * 100),
			}, {
				xPercent: xPercents[i],
				duration: (curX - distanceToLoop + totalWidth - curX) / pixelsPerSecond,
				immediateRender: false,
			}, distanceToLoop / pixelsPerSecond)
			.add("label" + i, distanceToStart / pixelsPerSecond);
			
			times[i] = distanceToStart / pixelsPerSecond;
		}
		
		return tl;
	}
</script>

<div bind:this={skillsContainer} class="skills h-full w-max flex flex-wrap gap-x-2 items-center">
	<span class="skillbar bg-black text-white">Learning About</span>
	<span class="skillbar bg-yellow-300 flex items-center gap-2"><Fa icon={faJs} /> Javascript</span>
	<span class="skillbar bg-green-300 flex items-center gap-2"><Fa icon={faVuejs} /> Vue</span>
	<span class="skillbar bg-blue-300 flex items-center gap-2"><Fa icon={faReact} /> React</span>
	<span class="skillbar bg-yellow-100 flex items-center gap-2"><Fa icon={faCss3} /> CSS</span>
	<span class="skillbar bg-pink-300 flex items-center gap-2"><Fa icon={faSass} /> Sass</span>
	<span class="skillbar bg-purple-300 flex items-center gap-2"><Fa icon={faHtml5} /> HTML5</span>
	<span class="skillbar bg-yellow-300 flex items-center gap-2"><Fa icon={faJava} /> Java</span>
	<span class="skillbar bg-red-300 flex items-center gap-2"><Fa icon={faPhp} /> PHP</span>
	<span class="skillbar bg-yellow-200 flex items-center gap-2"><Fa icon={faNode} /> NodeJs</span>
</div>
