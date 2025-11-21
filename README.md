# acm-react-proj

CAPSTONE PROJECT: THE MODERN REACT API EXPLORER

OBJECTIVE
Build a multi-page React Application that fetches data from a public API and displays it. 
You must demonstrate mastery of Modern React (Hooks), Components, Props, State, and Routing.

PRE-REQUISITE
Select ONE API from the provided list. 
Analyze it: Does it return a List (Array) or a Single Item (Object)?

-------------------------------------------------------------------------

PHASE 1: SETUP & ROUTING
Goal: Set up the project structure and client-side navigation.

1. Create Project: Run `npm create vite@latest my-api-project -- --template react`
2. Install Router: Run `npm install react-router-dom`
3. Setup Router: In `main.jsx`, wrap your <App /> inside <BrowserRouter>.
4. Navbar: Create `src/components/Navbar.jsx`.
   - Use the <Link to="/"> component, NOT <a href="/">.
   - Add links for "Home" and "About".
   - Render this Navbar in `App.jsx`.

💡 DOCUMENTATION HINT: 
HTML <a> tags cause a full page refresh, which resets your React state. 
<Link> swaps the view instantly without refreshing.

-------------------------------------------------------------------------

PHASE 2: THE "ABOUT" PAGE (STATIC COMPONENT)
Goal: Practice basic Functional Component syntax and JSX structure.

1. Create `src/pages/About.jsx`.
2. Define a function component: `const About = () => { ... }`
3. Return static JSX explaining which API you chose and why.
4. Export the component and add it to your Routes in `App.jsx`.

💡 DOCUMENTATION HINT: 
React components must start with a Capital Letter. 
They must return a single parent JSX element (or a Fragment <>...</>).

-------------------------------------------------------------------------

PHASE 3: THE "HOME" PAGE (LOGIC & STATE)
Goal: Use React Hooks (useState, useEffect) for data fetching.

1. Create `src/pages/Home.jsx`.
2. Import `useState` and `useEffect`.
3. Initialize State:
   - const [data, setData] = useState(null);
   - const [loading, setLoading] = useState(true);
   - const [error, setError] = useState(null);
4. Write the Effect:
   - Use `useEffect` to call an async function.
   - Fetch your API URL.
   - Convert response to JSON.
   - Save result to `setData`.
   - Set `setLoading(false)`.

💡 DOCUMENTATION HINT: 
Ensure your useEffect dependency array is empty `[]`. 
If you omit this, the fetch will run in an infinite loop and crash your browser.

-------------------------------------------------------------------------

PHASE 4: THE "CARD" COMPONENT (PROPS)
Goal: Practice Unidirectional Data Flow and Reusability.

1. Create `src/components/Card.jsx`.
2. This component must NOT fetch data. It only receives data via `props`.
3. Accept props relevant to your API (e.g., `props.title`, `props.imageUrl`).
4. Return JSX to display the content.
5. Add a CSS file to style this card (border, shadow, padding).

💡 DOCUMENTATION HINT: 
This is a "Presentational Component." It receives data from a parent and displays it.
It does not know where the data came from.

-------------------------------------------------------------------------

PHASE 5: INTEGRATION & RENDERING
Goal: Connect Logic (Home) to UI (Card) and handle Lists.

Return to `src/pages/Home.jsx`:

1. Handle Loading/Error:
   - If `loading` is true, return <h2>Loading...</h2>.
   - If `error` is true, return <h2>Error: {error}</h2>.

2. Render Data (Choose your path based on your API):

   PATH A: Your API returns a List (Array)
   - Use `data.map()` to loop through the array.
   - Return a <Card /> for each item.
   - IMPORTANT: You must add a unique `key` prop to the Card.

   PATH B: Your API returns a Single Object
   - Return a single <Card />.
   - Pass the specific data properties into the Card props.

💡 DOCUMENTATION HINT: 
When using `.map()`, React requires a unique `key` prop on the element being returned 
(e.g., <Card key={item.id} ... />) to optimize rendering updates.

-------------------------------------------------------------------------

FINAL CHECKLIST
[ ] Does the Navbar switch pages without refreshing?
[ ] Did you use Functional Components for everything?
[ ] Did you use `useState` to hold your API data?
[ ] Did you use `useEffect` to fetch the data on mount?
[ ] Did you pass data from Home to Card using `props`?
[ ] Does the UI show "Loading..." before the data appears?
[ ] If using a list, did you include the `key` prop?
