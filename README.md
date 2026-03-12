
<a id="readme-top"></a>

[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![project_license][license-shield]][license-url]
[![LinkedIn][linkedin-shield]][linkedin-url]



<!-- PROJECT LOGO -->
<br />
<div align="center">
  <a href="https://github.com/ManoGuzman/finca-desk">
    <img src="C:\Software\Dev\apps\finca-desk\assets\logo-finca-001.png" alt="Logo" width="80" height="80">
  </a>

<h3 align="center">Finca Desk</h3>

  <p align="center">
    Advisor-side tool for nature & eco tourism. Build itineraries, plan routes, manage transport, and track budgets — then share client-ready proposals in one link.
    <br />
    <a href="https://github.com/ManoGuzman/finca-desk"><strong>Explore the docs »</strong></a>
    <br />
    <br />
    <a href="https://github.com/ManoGuzman/finca-desk">View Demo</a>
    &middot;
    <a href="https://github.com/ManoGuzman/finca-desk/issues/new?labels=bug&template=bug-report---.md">Report Bug</a>
    &middot;
    <a href="https://github.com/ManoGuzman/finca-desk/issues/new?labels=enhancement&template=feature-request---.md">Request Feature</a>
  </p>
</div>



<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
  </ol>
</details>



<!-- ABOUT THE PROJECT -->
## About The Project

Finca Desk is the advisor-side desk tool for **La Finca Tours**, a nature & eco-tourism travel agency. It digitizes the manual quoting and itinerary workflow, letting advisors build client proposals through interactive templates with fixed and variable fields, then export and share them as polished PDFs in a single link.

The tool is built around **three core documents** produced in sequence:

### 1. Quote
A pre-sale pricing document with dynamic fields:
- Client name, airline, travel dates range, and number of passengers
- Flight cost, package cost, and additional items cost — summed automatically
- Infant variable: if any passenger is under 2 years old, price adjusts accordingly
- Promo price field for discounts or special offers
- Season pricing logic: high/low season rates calculated automatically per route and destination
- **Additionals** (optional, addable/removable):
  - Daily add-ons: quantity per day × price
  - Tours: name + price per tour
  - Luggage: number of legs × price
- List view with filters by route and destination; full CRUD (create, edit, delete, update)

### 2. General Info Document
A summary itinerary PDF generated from the quote, designed for early client communication:
- Total price pulled from the quote
- Full inclusion list from the quote package
- Tour descriptions (included and additional)
- Explicit exclusions section
- Additional services section
- Travel recommendations (optional free-text fields)
- Terms & conditions (fixed legal section, identical across all general info documents)

### 3. Formal Itinerary
A detailed, client-ready itinerary PDF built on the previous two documents:
- Flight details and schedule
- Accommodation (hotels, Airbnb)
- Luggage information
- Tour details with images and descriptions
- Travel recommendations tailored to the trip
- Terms & conditions (same fixed section as document 2)
- All sections are toggleable — advisors can include or exclude content before export

<p align="right">(<a href="#readme-top">back to top</a>)</p>



### Built With

* [![Next][Next.js]][Next-url]
* [![React][React.js]][React-url]
* [![TypeScript][TypeScript]][TypeScript-url]
* [![TailwindCSS][TailwindCSS]][Tailwind-url]
* [![PostgreSQL][PostgreSQL]][PostgreSQL-url]

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- GETTING STARTED -->
## Getting Started

### Prerequisites

- Node.js 18+
- pnpm
- PostgreSQL database (local or hosted)

```sh
npm install -g pnpm
```

### Installation

1. Clone the repo
   ```sh
   git clone https://github.com/ManoGuzman/finca-desk.git
   ```
2. Install dependencies
   ```sh
   pnpm install
   ```
3. Copy the environment variables template and fill in your values
   ```sh
   cp .env.example .env.local
   ```
4. Run database migrations
   ```sh
   pnpm db:migrate
   ```
5. Start the development server
   ```sh
   pnpm dev
   ```

The app runs at `http://localhost:3000`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- USAGE EXAMPLES -->
## Usage

1. **Create a quote** — fill in client details, select route and dates, add optional tours, luggage, and daily add-ons. Season pricing is applied automatically.
2. **Generate the general info document** — pull data from the quote, add recommendations, review inclusions and exclusions, export as PDF.
3. **Build the formal itinerary** — add flight info, accommodation, tour images, and finalize all sections before exporting as PDF.
4. **Share with the client** — every proposal has a shareable read-only link.

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- ROADMAP -->
## Roadmap

**Phase 1 — Finca Desk (current)**

- [ ] Advisor authentication
- [ ] Quote builder with dynamic fields and season pricing logic
  - [ ] Infant pricing variable
  - [ ] Optional additionals: daily add-ons, tours, luggage
  - [ ] Promo/discount field
- [ ] Quote list with filters by route and destination (CRUD)
- [ ] PDF export: Quote template with Finca branding
- [ ] General info document builder (from quote data)
  - [ ] Inclusions, exclusions, additional services sections
  - [ ] Travel recommendations (optional fields)
  - [ ] Fixed terms & conditions section
- [ ] Formal itinerary builder
  - [ ] Flight details, accommodation, luggage
  - [ ] Tours with images and descriptions
  - [ ] Toggleable sections before export
- [ ] Shareable client proposal link (`/proposal/[token]`)

**Phase 2 — Finca App**

- [ ] Client-facing mobile experience
- [ ] Booking and payment flows

See the [open issues](https://github.com/ManoGuzman/finca-desk/issues) for a full list of proposed features and known issues.

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- CONTRIBUTING -->
## Contributing

If you have a suggestion that would make this better, please fork the repo and create a pull request. You can also open an issue with the tag "enhancement".

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- LICENSE -->
## License

Distributed under the MIT License. See `LICENSE` for more information.

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- CONTACT -->
## Contact

Manuel Guzmán - [@linkedin_username](https://linkedin.com/in/manuel-guzmán-b87b841bb)

Project Link: [https://github.com/ManoGuzman/finca-desk](https://github.com/ManoGuzman/finca-desk)

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- MARKDOWN LINKS & IMAGES -->
[contributors-shield]: https://img.shields.io/github/contributors/ManoGuzman/finca-desk.svg?style=for-the-badge
[contributors-url]: https://github.com/ManoGuzman/finca-desk/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/ManoGuzman/finca-desk.svg?style=for-the-badge
[forks-url]: https://github.com/ManoGuzman/finca-desk/network/members
[stars-shield]: https://img.shields.io/github/stars/ManoGuzman/finca-desk.svg?style=for-the-badge
[stars-url]: https://github.com/ManoGuzman/finca-desk/stargazers
[issues-shield]: https://img.shields.io/github/issues/ManoGuzman/finca-desk.svg?style=for-the-badge
[issues-url]: https://github.com/ManoGuzman/finca-desk/issues
[license-shield]: https://img.shields.io/github/license/ManoGuzman/finca-desk.svg?style=for-the-badge
[license-url]: https://github.com/ManoGuzman/finca-desk/blob/master/LICENSE
[linkedin-shield]: https://img.shields.io/badge/-LinkedIn-black.svg?style=for-the-badge&logo=linkedin&colorB=555
[linkedin-url]: https://linkedin.com/in/linkedin_username
[product-screenshot]: images/screenshot.png
[Next.js]: https://img.shields.io/badge/next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white
[Next-url]: https://nextjs.org/
[React.js]: https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB
[React-url]: https://reactjs.org/
[TypeScript]: https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white
[TypeScript-url]: https://www.typescriptlang.org/
[TailwindCSS]: https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white
[Tailwind-url]: https://tailwindcss.com/
[PostgreSQL]: https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white
[PostgreSQL-url]: https://www.postgresql.org/
