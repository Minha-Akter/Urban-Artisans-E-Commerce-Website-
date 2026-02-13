# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.

## Admin dashboard (Netlify)

This project includes an Admin page at:

- `/#/admin`

### Recommended (real login): Netlify Identity
1. In Netlify Dashboard → **Site settings** → **Identity** → **Enable**.
2. Under **Registration preferences**, set to **Invite only**.
3. Invite your own email.
4. Open `/#/admin` and click **Log in**.

### Fallback (demo only): Local PIN
If you haven't enabled Netlify Identity yet, you can still access the Admin page using a simple local PIN.

- Default PIN: `admin123`
- Change it in: `src/pages/Admin.jsx` (`DEMO_PIN`)

### What the admin can do
- View KPI cards (products, orders, revenue)
- Export order history to CSV
- Clear order history (localStorage)
- Edit the product catalogue (stored in localStorage)
- Reset products back to the default static list
