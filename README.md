<p align="center"><img src="images/logo.svg" width="112" alt="Kadai AI logo"></p>

# Kadai AI

One panel for small Indian sellers on Flipkart, Amazon.in, Meesho and Shopify. It runs on your own Windows PC, and your orders, keys and accounts stay there.

**[Download for Windows](https://valuecompanies.in/download)** · Windows 10 or 11, 64-bit · [Website with install steps](https://valuecompanies.in)

![The Today screen, with sample orders](images/today.png)

## Please read first

- **This is a beta.** Check important numbers, such as GST and payouts, before you rely on them.
- **It updates itself.** Updates download and install without asking each time.
- **A paid version is coming.** When it starts, the tools stop until you buy a licence. You can always see, export and back up your own data. There is no date or price yet.
- **Windows may warn you** that the publisher is unknown, because the installer is not code-signed yet. Each release lists the installer's SHA-256 so you can check your download.

## What it does

| Area | What you get |
| --- | --- |
| Orders | All channels in one list, labels, packing station with video, returns, claims, missing money and shipping charge alerts |
| Products | Listings, stock sync, warehouse bins, photos, EAN barcodes, box and card design |
| Accounts | GST invoices, purchases, bank matching, GSTR working, profit per order |
| Marketing | Ads, keywords, Shopify store design, sale events |
| Customers | WhatsApp and email inbox, leads |
| Seller tabs | Amazon, Flipkart, Meesho, Shopify or any other seller site in one window. Reports you download there are brought in |
| Community | Rooms and encrypted private chats with other sellers, if you choose to join |
| Team | Worker logins with roles, plus your phone through your own Cloudflare Tunnel |

## Set it up

1. Run `KadaiAI-Setup-<version>.exe`.
2. Create the owner account with a PIN or password.
3. Type your business name, brands and GSTIN, and tick where you sell.
4. Open **Setup & Connect** and add your own API keys. Each card says where to get them and what they cost.
5. Add your products and their cost, so profit can be worked out.

You can use it without any API key: import the order reports you download from each marketplace.

## Your data

- Everything is saved in `%APPDATA%\Kadai AI\data` on your PC. Updating or uninstalling does not delete it.
- Keys are encrypted with Windows for your user account. The screen only shows the last 4 characters.
- Kadai AI talks to the services you connect, and to GitHub to look for updates. It sends your business data to nobody else.
- The seller community is optional. It gets only the name you choose and the messages you write. Private chats are encrypted on your PC, and leaving deletes everything you wrote.
- The server listens on this PC only, unless you turn on your own tunnel for your phone.

## Use it on your phone

See [Phone and other PCs](phone-and-other-pcs.md).

## Questions and problems

[Open an issue](https://github.com/nikilan013-ship-it/kadai-ai/issues). Issues are public, so leave out customer details and keys.

## Licence

You may use Kadai AI for your own business. You may not resell it, rebrand it or remove the licence check. The source code is not public. See [LICENSE](LICENSE).

Kadai AI is not connected to or approved by Flipkart, Amazon, Meesho, Shopify or any other company named here.
