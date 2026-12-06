# Home Depot App: Search Visibility Redesign

A clickable prototype of a redesigned Home Depot mobile home screen, built from my Figma design as part of a UI/UX design bootcamp.

**[▶ Try the live prototype](https://georgeosei-fosu.github.io/home-depot-search-redesign/)**. It works best on a phone, or in a desktop browser where it shows inside a phone frame.

> Concept project for learning purposes. Not affiliated with or endorsed by The Home Depot.

| Home | AI assistant | Assistant minimized |
| :---: | :---: | :---: |
| <img src="docs/home.png" width="240" alt="Home screen with pinned search bar, promo carousel and Recently Viewed" /> | <img src="docs/chat.png" width="240" alt="AI assistant answering a question about a dripping faucet" /> | <img src="docs/chat-minimized.png" width="240" alt="Home screen with the assistant bar showing the active conversation" /> |

## The redesign

- **Search always one tap away.** The search bar stays pinned at the top while you scroll, so shoppers never have to scroll back up to find it.
- **Seasonal promo carousel.** Swipe or tap through Halloween, Fall Savings and Appliances promotions.
- **Recently Viewed up front.** Pick up where you left off without searching again.
- **AI assistant for DIY questions.** Ask a project question ("My faucet keeps dripping") and get steps plus the parts you'll need.
- **Conversation stays with you.** Minimizing the assistant keeps the conversation in the bottom bar ("Fixing a dripping faucet · Continue"), so you can browse and come back.
- **Services you can find, without leaving the app.** In the current app, Services is hidden in the Me tab, and every option opens a web browser that asks you to sign in again. Two of them then send you back into the app with an "Open in app" button. In the redesign:
  - Services also appear on the Home screen, as four tiles with icons and a short description.
  - All four open inside the app, with no browser and no second login.
  - Opening a service from Me keeps the Me tab highlighted, so you don't lose your place.
  - Each service opens on the tool itself, not a promotion: rental availability, a working calculator, a booking form, and a video list.

## Platform approach: cross-platform

The redesign uses **one shared design for iPhone and Android**, built around Home Depot's brand, rather than two separate native designs that follow Apple's and Google's guidelines.

- **Why:** for a retail app, a consistent brand matters more than platform-specific styling. One design system is also cheaper and faster to build, and both phones get new features at the same time.
- **Speed for the user:** modern cross-platform apps feel about as fast as native ones for screens like these (lists, forms, product cards). The bigger speed gain comes from replacing the original app's in-app browser pages and second login with real app screens.
- **Platform behavior is kept:** the phone's own back gesture works (Android back, iPhone swipe in the browser). It closes a service or the assistant instead of leaving the app.

## Try it

| Do this | What happens |
| --- | --- |
| Scroll the home screen | The search bar stays pinned at the top |
| Tap or swipe the promo card | The carousel moves to the next promotion |
| Tap **Ask a question** | The assistant opens with a sample DIY conversation |
| Type a follow-up and send | Your message appears with a placeholder reply |
| Tap **⌄** in the assistant | It minimizes and the bar shows the conversation topic |
| Tap a tile under **Services** on Home | The service opens inside the app |
| **Project Calculators** → pick one, change the numbers | The estimate updates; **Add to cart** fills the Cart tab |
| **Installation Services** → pick a category, a day and a time | You get a booking confirmation, with no sign-in |
| **Me** tab → Services | The same four services; the Me tab stays highlighted |

The assistant, prices, rentals and videos use sample content. There's no real AI or booking behind them.

## Built with

- [React](https://react.dev/) + [Vite](https://vite.dev/)
- Plain CSS with design tokens taken from the Figma file
- Hosted on GitHub Pages

## Run it locally

You need [Node.js](https://nodejs.org/) installed.

```bash
npm install
npm run dev
```

Then open the address it prints (usually http://localhost:5173).

## Project structure

```
src/
├── App.jsx              # Navigation (tabs, open service), cart and chat state
├── data.js              # All text, prices and products: edit content here
├── styles.css           # Styles; colors and sizes from Figma are at the top
├── components/
│   ├── SearchHeader.jsx     # Pinned search bar
│   ├── HeroCarousel.jsx     # Swipeable promo cards
│   ├── RecentlyViewed.jsx
│   ├── ProductCard.jsx
│   ├── ShopByCategory.jsx
│   ├── ServicesSection.jsx  # Services tiles on Home
│   ├── TabBar.jsx           # Shop · Me · Store Mode · Cart
│   ├── Icon.jsx             # Line icons for tabs and services
│   ├── AssistantBar.jsx     # Docked "Ask a question" bar
│   └── ChatScreen.jsx       # AI assistant conversation
├── screens/
│   ├── HomeScreen.jsx
│   ├── MeScreen.jsx
│   ├── RentalScreen.jsx
│   ├── CalculatorsScreen.jsx
│   ├── InstallationScreen.jsx
│   ├── WorkshopsScreen.jsx
│   └── CartScreen.jsx
└── assets/              # Photos and icons exported from Figma
```

## Publishing updates

```bash
npm run deploy
```

This builds the site and publishes it to the `gh-pages` branch, which GitHub Pages serves at the live link above.
