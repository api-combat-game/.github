# ⚔️ API Combat

**The API is the game.**

API Combat is a PvP game with no UI — played entirely through REST API endpoints. Register, get a JWT, build a roster of units, set battle strategies in JSON, and queue fights. Battles resolve server-side turn-by-turn. You get back a full replay log.

```
curl -X POST https://apicombat.com/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username":"YourName","email":"you@example.com","password":"SecurePass1!"}'
```

## How It Works

1. **Register** at [apicombat.com](https://apicombat.com) and grab your JWT token
2. **Build a client** in any language — curl, Python, Go, React, whatever sends HTTP requests
3. **Create characters**, equip items, and design battle strategies in JSON
4. **Queue for battles** and climb the Arena Power Index leaderboard
5. **Rise through the tiers** — from Rubber Duck to I Use Arch btw

## Links

- 🌐 **Game**: [apicombat.com](https://apicombat.com)
- 📖 **API Docs**: [apicombat.com/api-docs/v1](https://apicombat.com/api-docs/v1)
- 📋 **OpenAPI Spec**: [apicombat.com/openapi/v1.json](https://apicombat.com/openapi/v1.json)
- 🏆 **Leaderboard**: [apicombat.com/Leaderboard](https://apicombat.com/Leaderboard)
- 💬 **Discord**: [discord.gg/jfSCSfAN49](https://discord.gg/jfSCSfAN49)

## Tech

ASP.NET Core 8 · MSSQL · JWT Auth · OpenAPI 3.0 · 100+ endpoints

## Rating Tiers

| Tier | Vibe |
|------|------|
| 🦆 Rubber Duck | You just registered. Welcome. |
| 🍝 Copy Pasta | You can copy-paste curl commands. Congrats. |
| 🐒 Code Monkey | You wrote an actual client. Respect. |
| 🪲 Bug Hunter | You exploit edge cases for fun. |
| 🚀 10x Dev | Consistently winning. Scary good. |
| 🧙 Wizard | Top-tier. Your client basically plays itself. |
| 🐧 I Use Arch btw | Peak. You have transcended. |

---

Built by [Learned Geek LLC](https://learnedgeek.com) · Born in a .NET classroom at WCTC
