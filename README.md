import React, { useEffect, useState, useRef } from "react";

// RecipeApp.jsx
// Single-file React component using Tailwind CSS.
// Drop into a React + Tailwind project as src/App.jsx (or any component) and render.

export default function RecipeApp() {
  // Search
  const [query, setQuery] = useState("");
  const [results, setResults] = useState([]);
  const [loading, setLoading] = useState(false);
  const [selected, setSelected] = useState(null); // full recipe detail

  // Favorites
  const [favorites, setFavorites] = useState(() => {
    try {
      return JSON.parse(localStorage.getItem("rb_favorites") || "[]");
    } catch { return []; }
  });

  // Meal planner: { Mon: [recipe], Tue: [], ... }
  const weekDays = ["Mon","Tue","Wed","Thu","Fri","Sat","Sun"];
  const [mealPlan, setMealPlan] = useState(() => {
    try {
      return JSON.parse(localStorage.getItem("rb_mealplan") || "{}");
    } catch { return {}; }
  });

  // UI state
  const [dark, setDark] = useState(() => JSON.parse(localStorage.getItem("rb_dark") || "false"));
  const [toast, setToast] = useState(null);

  // Timer state per step id
  const [timers, setTimers] = useState({});

  // Voice toggle
  const [voiceEnabled, setVoiceEnabled] = useState(false);

  useEffect(() => {
    localStorage.setItem("rb_favorites", JSON.stringify(favorites));
  }, [favorites]);

  useEffect(() => {
    localStorage.setItem("rb_mealplan", JSON.stringify(mealPlan));
  }, [mealPlan]);

  useEffect(() => {
    localStorage.setItem("rb_dark", JSON.stringify(dark));
    document.documentElement.classList.toggle("dark", dark);
  }, [dark]);

  useEffect(() => {
    if (toast) {
      const t = setTimeout(() => setToast(null), 3000);
      return () => clearTimeout(t);
    }
  }, [toast]);

  // --- API: TheMealDB used for demo (no API key) ---
  async function searchRecipes(q) {
    if (!q) {
      setResults([]);
      return;
    }
    setLoading(true);
    try {
      const res = await fetch(`https://www.themealdb.com/api/json/v1/1/search.php?s=${encodeURIComponent(q)}`);
      const data = await res.json();
      setResults(data.meals ?? []);
    } catch (err) {
      setToast("Search failed");
    } finally { setLoading(false); }
  }

  async function loadDetails(mealId) {
    setLoading(true);
    try {
      const res = await fetch(`https://www.themealdb.com/api/json/v1/1/lookup.php?i=${mealId}`);
      const data = await res.json();
      const meal = (data.meals && data.meals[0]) || null;
      if (meal) {
        // normalize ingredients
        const ingredients = [];
        for (let i=1;i<=20;i++){
          const ing = meal[`strIngredient${i}`];
          const measure = meal[`strMeasure${i}`];
          if (ing && ing.trim()) ingredients.push({ingredient: ing, measure});
        }
        // break instructions into steps (best-effort)
        const raw = meal.strInstructions || "";
        const steps = raw.split(/\r?\n\r?\n|(?<=\.)\s+/).filter(Boolean).map((s, idx) => ({ id: idx+1, text: s.trim() }));
        const normalized = { ...meal, ingredients, steps };
        setSelected(normalized);
      } else {
        setToast("No details found");
      }
    } catch (err) {
      setToast("Failed to load details");
    } finally { setLoading(false); }
  }

  // Favorites functions
  function toggleFavorite(recipe) {
    const exists = favorites.find(f => f.idMeal === recipe.idMeal);
    if (exists) {
      setFavorites(favorites.filter(f => f.idMeal !== recipe.idMeal));
      setToast("Removed from My Recipes");
    } else {
      setFavorites([recipe, ...favorites]);
      setToast("Added to My Recipes");
    }
  }

  // Meal planner drag & drop
  function onDragStart(e, recipe) {
    e.dataTransfer.setData("application/json", JSON.stringify(recipe));
  }
  function onDropToDay(e, day) {
    e.preventDefault();
    const json = e.dataTransfer.getData("application/json");
    if (!json) return;
    const recipe = JSON.parse(json);
    setMealPlan(prev => {
      const copy = { ...prev };
      copy[day] = [...(copy[day] || []), recipe];
      return copy;
    });
    setToast(`Added to ${day}`);
  }
  function allowDrop(e){ e.preventDefault(); }
  function removeFromDay(day, idx) {
    setMealPlan(prev => {
      const copy = { ...prev };
      if (!copy[day]) return prev;
      copy[day] = copy[day].filter((_,i)=>i!==idx);
      return copy;
    });
  }

  // Timers
  function startTimer(stepId, seconds) {
    setTimers(prev => {
      if (prev[stepId] && prev[stepId].running) return prev;
      const end = Date.now() + seconds*1000;
      return { ...prev, [stepId]: { remaining: seconds, running: true, end } };
    });
  }
  function pauseTimer(stepId) {
    setTimers(prev => {
      const t = prev[stepId]; if (!t) return prev;
      const remaining = Math.max(0, Math.ceil((t.end - Date.now())/1000));
      return { ...prev, [stepId]: { ...t, running:false, remaining } };
    });
  }
  function resetTimer(stepId) {
    setTimers(prev => { const t = prev[stepId]; if(!t) return prev; return { ...prev, [stepId]: { ...t, running:false, remaining: t.initial } }; });
  }

  // tick for running timers
  useEffect(()=>{
    const int = setInterval(()=>{
      setTimers(prev=>{
        const next = { ...prev };
        let changed = false;
        for (const id in prev){
          const t = prev[id];
          if (t.running){
            const rem = Math.max(0, Math.ceil((t.end - Date.now())/1000));
            if (rem !== t.remaining){ next[id] = { ...t, remaining: rem }; changed = true; }
            if (rem<=0){ next[id] = { ...t, running:false, remaining:0 }; changed = true; setToast(`Timer ${id} finished`); }
          }
        }
        return changed ? next : prev;
      });
    }, 500);
    return ()=>clearInterval(int);
  }, []);

  // Voice guidance
  function speak(text){
    if (!voiceEnabled) return;
    if ('speechSynthesis' in window) {
      speechSynthesis.cancel();
      const u = new SpeechSynthesisUtterance(text);
      window.speechSynthesis.speak(u);
    }
  }

  // Shopping list generation
  function generateShoppingList() {
    const items = {};
    Object.values(mealPlan).flat().forEach(meal => {
      // meal may be from TheMealDB; ingredients array stored in favorites/details
      (meal.ingredients || []).forEach(i => {
        const key = i.ingredient.trim();
        if (!key) return;
        items[key] = (items[key] || 0) + 1; // simple count
      });
    });
    return items;
  }

  // Helpers
  function showToast(msg){ setToast(msg); }

  // --- UI ---
  return (
    <div className="min-h-screen bg-gray-50 dark:bg-gray-900 text-gray-900 dark:text-gray-100 p-4">
      <div className="max-w-7xl mx-auto">
        <header className="flex items-center justify-between mb-4">
          <h1 className="text-2xl font-bold">Recipe Buddy</h1>
          <div className="flex items-center gap-3">
            <label className="flex items-center gap-2 text-sm">
              <input type="checkbox" checked={voiceEnabled} onChange={e=>setVoiceEnabled(e.target.checked)} /> Voice
            </label>
            <button onClick={()=>setDark(d=>!d)} className="px-3 py-1 rounded bg-gray-200 dark:bg-gray-800">{dark? 'Light':'Dark'}</button>
            <button onClick={()=>{ setSelected(null); setResults([]); setQuery(''); }} className="px-3 py-1 rounded bg-green-400 text-white">Home</button>
          </div>
        </header>

        <main className="grid grid-cols-1 lg:grid-cols-3 gap-6">
          {/* Left: Search & results */}
          <section className="col-span-1">
            <div className="p-4 rounded-lg bg-white dark:bg-gray-800 shadow">
              <div className="flex gap-2">
                <input value={query} onChange={e=>setQuery(e.target.value)} placeholder="Search recipes (e.g., chicken, pasta)" className="flex-1 px-3 py-2 rounded border" />
                <button onClick={()=>searchRecipes(query)} className="px-4 py-2 bg-blue-600 text-white rounded">Search</button>
              </div>
              <p className="text-xs mt-2">Search powered by TheMealDB (demo). To use Spoonacular replace API calls accordingly.</p>
            </div>

            <div className="mt-4 grid gap-3">
              {loading && <div className="p-3 bg-white dark:bg-gray-800 rounded shadow">Loading...</div>}
              {results.map(r=> (
                <div key={r.idMeal} draggable onDragStart={(e)=>onDragStart(e, r)} className="p-3 bg-white dark:bg-gray-800 rounded shadow flex gap-3 items-center">
                  <img src={r.strMealThumb} alt="thumb" className="w-20 h-20 rounded object-cover" />
                  <div className="flex-1">
                    <div className="flex justify-between items-center">
                      <h3 className="font-semibold">{r.strMeal}</h3>
                      <div className="flex gap-1">
                        <button onClick={()=>{ loadDetails(r.idMeal); }} className="text-sm px-2 py-1 rounded bg-indigo-600 text-white">View</button>
                        <button onClick={()=>toggleFavorite(r)} className="text-sm px-2 py-1 rounded bg-yellow-400">{favorites.some(f=>f.idMeal===r.idMeal)?'Unfav':'Fav'}</button>
                      </div>
                    </div>
                    <p className="text-xs mt-1">Category: {r.strCategory || '—'}</p>
                  </div>
                </div>
              ))}
              {!loading && results.length===0 && <div className="p-3 text-sm text-gray-500">No results yet — try searching for "chicken" or "pasta".</div>}
            </div>

            {/* Favorites */}
            <div className="mt-6 p-4 bg-white dark:bg-gray-800 rounded shadow">
              <h3 className="font-semibold mb-2">My Recipes</h3>
              {favorites.length===0 && <div className="text-sm text-gray-500">No favorites yet.</div>}
              <div className="grid gap-2">
                {favorites.map(f=> (
                  <div key={f.idMeal} className="flex items-center gap-3">
                    <img src={f.strMealThumb} className="w-12 h-12 object-cover rounded" />
                    <div className="flex-1">
                      <div className="flex justify-between items-center">
                        <div className="text-sm">{f.strMeal}</div>
                        <div className="flex gap-1">
                          <button onClick={()=>loadDetails(f.idMeal)} className="text-xs px-2 py-1 rounded bg-indigo-600 text-white">View</button>
                          <button onClick={()=>toggleFavorite(f)} className="text-xs px-2 py-1 rounded bg-red-400">Remove</button>
                        </div>
                      </div>
                    </div>
                  </div>
                ))}
              </div>
            </div>

          </section>

          {/* Middle: Recipe Detail */}
          <section className="col-span-1 lg:col-span-1">
            <div className="p-4 rounded-lg bg-white dark:bg-gray-800 shadow min-h-[200px]">
              {selected ? (
                <div>
                  <div className="flex gap-4">
                    <img src={selected.strMealThumb} className="w-36 h-36 object-cover rounded" />
                    <div>
                      <h2 className="text-xl font-bold">{selected.strMeal}</h2>
                      <p className="text-sm">Category: {selected.strCategory} | Area: {selected.strArea}</p>
                      <div className="mt-2 flex gap-2">
                        <button onClick={()=>toggleFavorite(selected)} className="px-3 py-1 rounded bg-yellow-400">{favorites.some(f=>f.idMeal===selected.idMeal)?'Unfav':'Fav'}</button>
                        <button onClick={()=>{ setSelected(null); }} className="px-3 py-1 rounded bg-gray-200">Close</button>
                      </div>
                    </div>
                  </div>

                  <div className="mt-4 grid grid-cols-1 md:grid-cols-2 gap-4">
                    <div>
                      <h4 className="font-semibold">Ingredients</h4>
                      <ul className="list-disc ml-5 mt-2 text-sm">
                        {selected.ingredients.map((it,i)=> <li key={i}>{it.ingredient} — {it.measure}</li>)}
                      </ul>
                    </div>

                    <div>
                      <h4 className="font-semibold">Nutrition</h4>
                      <p className="text-sm">Nutrition info not available in TheMealDB; replace with Spoonacular for nutrition.</p>
                    </div>
                  </div>

                  <div className="mt-4">
                    <h4 className="font-semibold">Instructions</h4>
                    <div className="mt-2 space-y-2">
                      {selected.steps.map(step=> (
                        <div key={step.id} className="p-3 rounded bg-gray-100 dark:bg-gray-700">
                          <div className="flex justify-between items-start">
                            <div className="flex-1">
                              <strong>Step {step.id}.</strong>
                              <p className="mt-1 text-sm">{step.text}</p>
                            </div>
                            <div className="flex flex-col items-end gap-1 ml-4">
                              <div className="text-xs">Timer (sec)</div>
                              <div className="flex gap-1">
                                <input type="number" min={0} placeholder="0" className="w-20 px-2 py-1 rounded border dark:bg-gray-600" onChange={(e)=>{
                                  const sec = Number(e.target.value || 0);
                                  setTimers(prev=>({ ...prev, [step.id]: { ...prev[step.id], initial: sec, remaining: sec, running:false } }));
                                }} />
                                <button onClick={()=>{ const t = timers[step.id]; const sec = t?.remaining ?? t?.initial ?? 0; if (sec>0) startTimer(step.id, sec); }} className="px-2 py-1 rounded bg-green-500 text-white text-sm">Start</button>
                                <button onClick={()=>pauseTimer(step.id)} className="px-2 py-1 rounded bg-yellow-400 text-sm">Pause</button>
                              </div>
                              <div className="text-sm mt-1">{timers[step.id]?.remaining ?? timers[step.id]?.initial ?? 0}s</div>
                              <div className="flex gap-1 mt-1">
                                <button onClick={()=>speak(step.text)} className="text-xs px-2 py-1 rounded bg-indigo-500 text-white">Speak</button>
                              </div>
                            </div>
                          </div>
                        </div>
                      ))}
                    </div>
                  </div>
                </div>
              ) : (
                <div className="text-sm text-gray-500">Select a recipe to see details.</div>
              )}
            </div>
          </section>

          {/* Right: Meal planner */}
          <section className="col-span-1 lg:col-span-1">
            <div className="p-4 rounded-lg bg-white dark:bg-gray-800 shadow">
              <h3 className="font-semibold">Weekly Meal Planner</h3>
              <p className="text-xs text-gray-500">Drag a recipe card onto a day to add it.</p>

              <div className="grid grid-cols-1 gap-2 mt-3">
                {weekDays.map(d => (
                  <div key={d} onDrop={(e)=>onDropToDay(e,d)} onDragOver={allowDrop} className="p-2 rounded border bg-gray-50 dark:bg-gray-700">
                    <div className="flex justify-between items-center">
                      <strong>{d}</strong>
                      <button onClick={()=>{ setMealPlan(prev=>({ ...prev, [d]: [] })); showToast(`Cleared ${d}`); }} className="text-xs px-2 py-1 rounded bg-red-400">Clear</button>
                    </div>
                    <div className="mt-2 space-y-2">
                      {(mealPlan[d] || []).map((m,idx)=> (
                        <div key={m.idMeal+idx} className="flex items-center gap-3 bg-white dark:bg-gray-800 p-2 rounded">
                          <img src={m.strMealThumb} className="w-10 h-10 object-cover rounded" />
                          <div className="flex-1 text-sm">{m.strMeal}</div>
                          <div className="flex gap-1">
                            <button onClick={()=>loadDetails(m.idMeal)} className="text-xs px-2 py-1 rounded bg-indigo-600 text-white">View</button>
                            <button onClick={()=>removeFromDay(d, idx)} className="text-xs px-2 py-1 rounded bg-red-400">Remove</button>
                          </div>
                        </div>
                      ))}
                    </div>
                  </div>
                ))}
              </div>

              <div className="mt-4">
                <button onClick={()=>{
                  const list = generateShoppingList();
                  const pretty = Object.entries(list).map(([k,v])=>`${k} x${v}`).join('\n');
                  if (!pretty) setToast('No items in shopping list');
                  else alert(`Shopping list:\n\n${pretty}`);
                }} className="px-3 py-2 rounded bg-blue-600 text-white">Generate Shopping List</button>
              </div>
            </div>

            <div className="mt-4 p-4 rounded-lg bg-white dark:bg-gray-800 shadow">
              <h3 className="font-semibold">Quick Tips</h3>
              <ul className="list-disc ml-5 mt-2 text-sm">
                <li>Use the search to find recipes. Drag results into the planner.</li>
                <li>Click a recipe's View to open full steps and timers.</li>
                <li>Favorites are persistent via localStorage.</li>
              </ul>
            </div>
          </section>

        </main>
      </div>

      {/* Toast */}
      {toast && (
        <div className="fixed bottom-6 right-6 bg-black text-white px-4 py-2 rounded shadow">{toast}</div>
      )}
    </div>
  );
}

/*
Notes:
- This component uses TheMealDB (no API key) for a demo search and details. To use Spoonacular replace the searchRecipes and loadDetails functions with your own endpoints and map fields accordingly.
- Tailwind CSS is used for styling. Add to an existing React + Tailwind project.
- Timers are naive and use the step id as a key; if the same step id is reused between recipes you may want to namespace timers by recipe+step.
- Voice uses the Web Speech API (speechSynthesis); it will not work on unsupported browsers.
- Meal planner uses HTML5 drag-and-drop; for a more polished experience consider react-dnd.
*/







Recipe Buddy is a full-featured web application that lets you search, view, and save recipes, follow step-by-step cooking instructions with built-in timers, and plan meals for the entire week—all in one place.

Recipe Search – Find delicious recipes using TheMealDB
 API (or replace with Spoonacular).

Recipe Details – View ingredients, step-by-step instructions, cooking timers, and nutrition info (if available).

Favorites (My Recipes) – Save your favorite recipes to localStorage for quick access anytime.

Weekly Meal Planner – Drag & drop recipes into a 7-day calendar and persist plans locally.

Shopping List – Automatically generate a grocery list from your weekly plan.

Voice Instructions – Optional voice guidance using the Web Speech API for hands-free cooking.

Dark/Light Mode – Toggle between light and dark themes with toast notifications.

Frontend: React, Tailwind CSS
API: TheMealDB
Storage: Browser localStorage for favorites, meal planner, and theme settings
Extras: Web Speech API for voice instructions.


