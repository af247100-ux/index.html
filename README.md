<!DOCTYPE html>
<meta name="viewport" content="width=device-width, initial-scale=1">
<h1>Places Passing By</h1>
<button id="start">Start</button>
<p id="status"></p>
<h2 id="title"></h2>
<p id="story"></p>

<script>
const $ = id => document.getElementById(id);
const seen = new Set();
let last = null, busy = false;

function say(text) {
  speechSynthesis.speak(new SpeechSynthesisUtterance(text));
}

// approximate distance in metres
function distance(a, b) {
  const x = (b.longitude - a.longitude) * Math.cos(a.latitude * Math.PI / 180);
  const y = b.latitude - a.latitude;
  return Math.hypot(x, y) * 111320;
}

async function update(pos) {
  const here = pos.coords;
  if (busy || speechSynthesis.speaking) return;
  if (last && distance(last, here) < 200) return;
  busy = true;
  try {
    const url = "https://en.wikipedia.org/w/api.php?action=query&list=geosearch"
      + `&gscoord=${here.latitude}|${here.longitude}`
      + "&gsradius=1000&gslimit=20&format=json&origin=*";
    const data = await (await fetch(url)).json();
    const place = data.query.geosearch.find(p => !seen.has(p.pageid));
    if (place) {
      const res = await fetch("https://en.wikipedia.org/api/rest_v1/page/summary/"
        + encodeURIComponent(place.title));
      const info = await res.json();
      seen.add(place.pageid);
      $("title").textContent = place.title;
      $("story").textContent = info.extract;
      say(place.title + ". " + info.extract);
    }
    last = here;
    $("status").textContent = "Listening for places...";
  } catch (e) {
    $("status").textContent = "Couldn't load. Will try again.";
  }
  busy = false;
}

$("start").onclick = () => {
  say("Starting");
  navigator.wakeLock?.request("screen").catch(() => {});
  navigator.geolocation.watchPosition(update,
    err => $("status").textContent = err.message,
    { enableHighAccuracy: true });
};
</script>
