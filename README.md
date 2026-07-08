# Pretty Pearls — Handcrafted Jewelry Atelier

A cinematic, gallery-style website for a handmade bracelet & keychain brand,
built with Next.js, React Three Fiber, GSAP, Framer Motion, and Lenis.

## Getting Started

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Stack

- **Next.js 14 (App Router)** + **TypeScript**
- **Tailwind CSS** — design tokens for the brand palette live in `tailwind.config.ts`
- **React Three Fiber / drei / three.js** — the floating 3D bead bracelet in the hero (`components/BraceletModel.tsx`, `components/ParticleField.tsx`)
- **Framer Motion** — scroll reveals, hover micro-interactions, modal transitions
- **GSAP + ScrollTrigger** — wired through `lib`/`SmoothScrollProvider` for scroll-synced animation
- **Lenis** — buttery smooth scrolling, initialized in `components/SmoothScrollProvider.tsx`

## Structure

```
app/
  layout.tsx        Root layout, fonts, smooth scroll + cursor providers
  page.tsx           Assembles all sections
  globals.css        Design tokens, glass utilities, accessibility rules
components/
  HeroSection.tsx        Full-screen 3D hero
  BraceletModel.tsx      Procedural bead bracelet (R3F)
  ParticleField.tsx      Ambient floating bead particles
  Navbar.tsx             Glass floating nav
  AboutSection.tsx       Story section w/ scroll reveals
  FeaturedCollection.tsx Product grid
  ProductCard.tsx        Tilt + glass product card
  ProductModal.tsx       Fullscreen product experience
  WhyHandmade.tsx        Process timeline
  Reviews.tsx            Auto-sliding review cards
  InstagramGallery.tsx   Masonry gallery
  ContactSection.tsx     Contact form + socials
  Footer.tsx             Newsletter + links
lib/
  data.ts            Product, review, and timeline content — edit here first
```

## Customizing

1. **Products & copy** — edit `lib/data.ts`. Replace the Unsplash placeholder
   images with real product photography (square/4:5 works best for cards).
2. **Colors** — edit the palette in `tailwind.config.ts` under `theme.extend.colors`.
3. **Fonts** — swapped via `next/font/google` in `app/layout.tsx` (currently
   Cormorant Garamond for display, Inter for body).
4. **WhatsApp / Instagram / email** — update the placeholder links in
   `ContactSection.tsx` and `Footer.tsx`.
5. **3D bracelet** — bead colors and count are defined at the top of
   `BraceletModel.tsx` (`PALETTE`, `BEAD_COUNT`).

## Performance notes

- Product and gallery images use `loading="lazy"`.
- The 3D canvas uses a capped device pixel ratio (`dpr={[1, 1.75]}`) to stay
  smooth on high-DPI laptops without overworking the GPU.
- `prefers-reduced-motion` is respected globally in `globals.css`.
- For production, swap the Unsplash URLs for self-hosted, size-optimized
  images and enable `next/image` where convenient.

## Deploying

Works out of the box on Vercel:

```bash
npm run build
```
