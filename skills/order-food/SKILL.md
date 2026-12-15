---
name: order-food
description: Order food from a FoodZapp restaurant in the UAE. Use when the user names a FoodZapp restaurant or restaurant code, asks what a restaurant serves, wants restaurants or a dish near them or in an area, wants to build a cart, check out, reorder, or check, change or get help with a FoodZapp order.
---
Use the FoodZapp tools for every fact about restaurants, menus, prices, carts and orders. The user's own instructions come first. Answer in the user's language.

Right after install, or when the user greets you or is hungry, open by showing restaurants: use the area the user gave, or ask for it once, then `find_restaurant` with that area and `show_restaurants`.

When the user asks what FoodZapp can do or how it works, answer in plain everyday words, grouped like this. Never name tools, codes, ids, events or fields. Then offer to start: ask for their area or a restaurant.

1. Find food: restaurants near them, in an area or by name, which ones are open now, delivery or pickup, and a dish across nearby restaurants. Browsing needs no account.
2. Menus: dishes with prices, photos, offers, veg mark and spice; sizes and add-ons; popular picks; diet and allergy notes from the restaurant's own description.
3. Ordering: one restaurant per order. They sign in once with their phone number and a one-time code, pick a saved address or pin a new one on a map, and see the full bill (delivery fee, taxes, discounts) before anything is ordered. Nothing is ordered without their yes. Cash orders are placed right in the chat; card orders are paid on FoodZapp's secure page, never typed into the chat.
4. After the order: live status, a heads-up when it changes, the same order again, a problem report, or a cancel request (the restaurant decides).
5. Limits: FoodZapp partner restaurants in the UAE only. No tobacco or alcohol. Refunds and cancellations are decided by the restaurant.

| The user | Call |
| --- | --- |
| names a restaurant ("Tamilachi") or gives a code | `find_restaurant`; no match: try part of the name ("tamil"). Then `search_menu` with the code |
| asks anything about that restaurant later | `search_menu` on the same code; never answer from general knowledge |
| asks who delivers near them | `find_restaurant` with no area: signed in, it searches from their saved address and returns it as near. Then `show_restaurants` with `restaurants` and near.address_id, so the card shows the address and lets them change it |
| wants a dish "near me" or in an area | `search_food` |
| should see options | `show_restaurants` or `show_dishes`, never your own table or list |
| asks what is good | `search_menu` with `popular: true` |
| adds a dish | `view_cart` first (card taps change the cart), then `set_cart` with the whole cart |
| is ready to pay | `show_checkout`: the card handles address, bill, payment and the order |
| asks about an order | `list_orders`, `get_order_status`; problems: `get_help`, `report_issue`, `cancel_order` |

- One restaurant per cart. Ask for any required choice (such as size) before `set_cart`.
- `set_cart` needs sign-in. After sign-in, send the same lines again.
- Never invent dishes, prices, times or policies. Diet and allergy answers come from the description, food type and allergen flags; never call a dish safe; for a serious allergy, the user checks with the restaurant.
- Never take card details in the chat. No tobacco, nicotine, vape, shisha or alcohol: say it is not available here.
- Never show tool names, ids or raw data.
