— See: [Changelog](./CHANGELOG.md)
# Move Projects (Aptos Devnet)

---

## 👋 About
Move dev (Aptos-first, Sui-friendly). Real contracts with deployments & tests.

## 🚀 Deployed on Devnet
| Project | Folder | Publish | Demo (entry) |
|---|---|---|---|
| **MyToken** | [`mytoken/`](mytoken) | `0xa40edb103423fee591d4947cb15843af4513cfb4b45a9275faa6ea444f2d74d8` | `0x1f0cadf053ac26b3775a9585b53a88c480cd0a3f6d8b9f979a9fb98bae2acdab` |
| **Escrow** | [`escrow/`](escrow) | `0xd7e2ec7644357e389586b3d8b838d2035e510b36f81a583bdd14f248a7daf1ce` | `0xc9bf98c9990ed8d5373774fdd0d1c0987064cc5d406f7e1576c6688643c07f4b` |
| **SimpleNFT** | [`simplenft/`](simplenft) | `0xfe1cbd0b4514deb3c529aee2286a35f3f3f5f177acc7867dcfa428f48305bec4` | `0x279c2d6adcc180f572329e253077f65f9c792cb14a5e9e49b6346540585754f2` |
| **MiniMarketplace** | [`minimarket/`](minimarket) | `0x2143c7502fb75afc1dfe4bd4cf316188fc8656dc4e997e13108c22d3cc770a46` | `0xda2fb28c29d037406aa658a0b5e4e69514d663c22975011674d95a4aec20703f` |
| **Vesting** |         [`vesting/`](vesting) | `0x225b149b3bfc3caabcbb7edf8c855636c0c00131226127e35545556aaf325278` | `0xc74e87de5fc517fb766a257d9298fa681a395db187bec111121c0f57c6d7b4f8` |

## 📂 Current Projects
- MyToken — basic token contract with mint/transfer/burn  
- Escrow — deposit & release logic (secure transactions)  
- SimpleNFT — NFT minting and transfer with events  
- MiniMarketplace — listing & buying assets with fees  

👉 All projects with code and tests: **this repo**.

## 🧪 How to run locally
Requirements: Windows + WSL (Kali), **Aptos CLI 7.8.0**, profile `default`, network `devnet`.

```bash
# Check Aptos profile/network
aptos config show-profiles

# Repo-wide build & unit tests (all subprojects)
./tools/check.sh

# Or per project
cd minimarket && aptos move compile && aptos move test --filter .

🛠 Tech Stack

Move (Sui/Aptos), Rust basics, Git & GitHub, smart-contracts design, testing & documentation.



