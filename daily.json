#!/usr/bin/env node
// scripts/fetch-data.js
// 選用的輔助腳本，Claude Code 可用來查天氣
// 使用方式：node scripts/fetch-data.js --city Taipei

const https = require('https');
function get(url){
  return new Promise((res, rej) => {
    https.get(url, r => {
      let d = '';
      r.on('data', c => d += c);
      r.on('end', () => { try { res(JSON.parse(d)); } catch(e){ rej(e); } });
    }).on('error', rej);
  });
}

const city = process.argv[process.argv.indexOf('--city')+1] || 'Taipei';

(async () => {
  const d = await get(`https://wttr.in/${encodeURIComponent(city)}?format=j1`);
  const c = d.current_condition[0];
  console.log(JSON.stringify({
    condition: c.weatherDesc[0].value,
    temp: parseInt(c.temp_C),
    humidity: parseInt(c.humidity),
    feels_like: parseInt(c.FeelsLikeC),
  }, null, 2));
})();
