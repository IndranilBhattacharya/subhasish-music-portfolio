<p align="center">
  <a href="https://subhasishmusic.com/">
    <img src="assets/icons/subhasish_logo_s.png" alt="Subhasish Music logo" width="96" />
  </a>
</p>

<h1 align="center">Subhasish Music</h1>

<p align="center">
  <strong>Music that keeps you in Loop</strong><br />
  The official portfolio of Subhasish Chakraborty &middot; Producer, Composer &amp; Singer
</p>

<p align="center">
  <a href="https://subhasishmusic.com/"><strong>Official website</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://subhasishmusic.com/#my-songs"><strong>Listen to releases</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://subhasishmusic.com/samples-store"><strong>Sample store</strong></a>
</p>

---

## About the project

Subhasish Music brings together original releases, artist collaborations, and production resources. The portfolio features recent YouTube releases and links to streaming platforms including Spotify and Apple Music. The sample store offers free and paid downloads for music producers.

## Built with

| Area | Technologies |
| :--- | :--- |
| Website | Next.js, React, TypeScript, Tailwind CSS |
| Animation and 3D | Framer Motion, GSAP, Three.js |
| Release feed | YouTube Data API |
| Sample store | Supabase, Razorpay, Resend |

## Run locally

Use Node.js 24 and npm. From the repository root, run the following commands.

```bash
npm ci
npm run dev
```

Open [localhost:3000](http://localhost:3000) to view the portfolio. Use `npm run lint` for lint checks and `npm run build` to create a production build.

The YouTube release feed uses `NEXT_PUBLIC_GOOGLE_CLOUD_API_KEY` and `NEXT_PUBLIC_YT_CHANNEL_ID` in `.env.local`. The sample store requires a Supabase project set up with the [database schema](supabase/schema.sql). Payment and email delivery use Razorpay and Resend credentials.

## Project layout

| Path | Purpose |
| :--- | :--- |
| [`pages/index.tsx`](pages/index.tsx) | Portfolio homepage and YouTube release feed |
| [`pages/samples-store/`](pages/samples-store) | Sample catalog and checkout confirmation |
| [`pages/api/`](pages/api) | Payment verification, licensing, and downloads |
| [`components/`](components) | Portfolio, animation, and store components |
| [`public/`](public) | Artist imagery, icons, and web app manifest |

## License

The source code is available under the [MIT License](LICENSE).
