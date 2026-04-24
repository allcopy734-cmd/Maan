import { Card, CardContent } from "@/components/ui/card"; import { Button } from "@/components/ui/button"; import { motion } from "framer-motion"; import { useState } from "react";

export default function MaanSportsApp() { const [page, setPage] = useState("home");

const players = [ { name: "Abdirahmaan", role: "Striker", goals: 12 }, { name: "Sufiyaan", role: "Midfielder", goals: 5 }, { name: "Abdihafiid", role: "Defender", goals: 2 }, { name: "Mucaad", role: "Goalkeeper", goals: 0 }, { name: "Zakariye", role: "Winger", goals: 7 }, ];

const renderPage = () => { if (page === "players") { return ( <Card className="rounded-2xl shadow-md"> <CardContent className="p-4"> <h3 className="font-bold text-lg mb-2">Players</h3> <ul className="space-y-2 text-gray-700"> {players.map((p, i) => ( <li key={i}>⚽ {p.name} - {p.role} ({p.goals} goals)</li> ))} </ul> </CardContent> </Card> ); }

if (page === "matches") {
  return (
    <Card className="rounded-2xl shadow-md">
      <CardContent className="p-4">
        <h3 className="font-bold text-lg mb-2">Matches</h3>
        <ul className="space-y-2 text-gray-700">
          <li>🏆 MAAN SC vs Team A - Friday</li>
          <li>🏆 MAAN SC vs Team B - Sunday</li>
          <li>🏆 MAAN SC vs Team C - Next Week</li>
        </ul>
      </CardContent>
    </Card>
  );
}

if (page === "stats") {
  return (
    <Card className="rounded-2xl shadow-md">
      <CardContent className="p-4">
        <h3 className="font-bold text-lg mb-2">Team Stats</h3>
        <p className="text-gray-700">Matches Played: 10</p>
        <p className="text-gray-700">Wins: 6</p>
        <p className="text-gray-700">Draws: 2</p>
        <p className="text-gray-700">Losses: 2</p>
      </CardContent>
    </Card>
  );
}

if (page === "jersey") {
  return (
    <Card className="rounded-2xl shadow-md">
      <CardContent className="p-4 text-center">
        <h3 className="font-bold text-lg mb-2">Jersey Design</h3>
        <div className="w-32 h-40 mx-auto bg-green-500 rounded-xl flex items-center justify-center text-white font-bold">
          MAAN KIT
        </div>
        <p className="text-gray-700 mt-2">Home Kit - Green & White</p>
      </CardContent>
    </Card>
  );
}

if (page === "news") {
  return (
    <Card className="rounded-2xl shadow-md">
      <CardContent className="p-4">
        <h3 className="font-bold text-lg mb-2">News</h3>
        <p className="text-gray-700">
          MAAN Sports Club waxay bilaabaysaa tababar cusub iyo tartan rasmi ah ⚽🔥
        </p>
      </CardContent>
    </Card>
  );
}

if (page === "contact") {
  return (
    <Card className="rounded-2xl shadow-md">
      <CardContent className="p-4">
        <h3 className="font-bold text-lg mb-2">Contact</h3>
        <p className="text-gray-700">Email: maanclub@email.com</p>
        <p className="text-gray-700">Phone: +252 61 0000000</p>
      </CardContent>
    </Card>
  );
}

return (
  <div className="space-y-4">
    <Card className="rounded-2xl shadow-md">
      <CardContent className="p-6 text-center">
        <div className="w-24 h-24 mx-auto bg-green-200 rounded-full flex items-center justify-center text-green-800 font-bold">
          MAAN
        </div>
        <h2 className="mt-3 text-xl font-semibold">Welcome to MAAN Sports Club</h2>
      </CardContent>
    </Card>

    <div className="grid grid-cols-2 gap-3">
      <Button onClick={() => setPage("players")} className="rounded-2xl">Players</Button>
      <Button onClick={() => setPage("matches")} className="rounded-2xl">Matches</Button>
      <Button onClick={() => setPage("stats")} className="rounded-2xl">Stats</Button>
      <Button onClick={() => setPage("jersey")} className="rounded-2xl">Jersey</Button>
      <Button onClick={() => setPage("news")} className="rounded-2xl">News</Button>
      <Button onClick={() => setPage("contact")} className="rounded-2xl">Contact</Button>
    </div>
  </div>
);

};

return ( <div className="min-h-screen bg-green-50 p-4"> <motion.div className="text-center mb-6"> <h1 className="text-3xl font-bold text-green-700">MAAN Sports Club</h1> <p className="text-gray-600">Advanced Football Club App</p> </motion.div>

<div className="flex flex-wrap gap-2 justify-center mb-4">
    <Button onClick={() => setPage("home")} variant="outline">Home</Button>
    <Button onClick={() => setPage("players")} variant="outline">Players</Button>
    <Button onClick={() => setPage("matches")} variant="outline">Matches</Button>
    <Button onClick={() => setPage("stats")} variant="outline">Stats</Button>
    <Button onClick={() => setPage("jersey")} variant="outline">Jersey</Button>
    <Button onClick={() => setPage("news")} variant="outline">News</Button>
    <Button onClick={() => setPage("contact")} variant="outline">Contact</Button>
  </div>

  {renderPage()}

  <div className="text-center text-sm text-gray-500 mt-6">
    MAAN Sports Club © 2026
  </div>
</div>

); }# Maan
Www
