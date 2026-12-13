# Team 3 · Formula E Thermal Management

A one-page website explaining how our Formula E race car gets rid of **40 kW** of battery and motor heat.

- Interactive 3D car (drag to rotate, click **Cooling system** to see coolant and airflow)
- Where the 40 kW comes from (battery / inverter / motor)
- How the cooling loop works, step by step
- Live calculator for coolant flow and radiator size (Q = ṁ·cp·ΔT)
- Our design choices and the reasons for them

Everything is in `index.html`. Nothing needs to be installed or built.

## Put it online with GitHub Pages

1. Create a new **public** repository on GitHub (for example `formula-e-cooling`).
2. Click **Add file → Upload files**, drag in `index.html` and `README.md`, then click **Commit changes**.
3. Go to **Settings → Pages**. Under *Build and deployment*, set **Source** to *Deploy from a branch*,
   choose branch **main** and folder **/ (root)**, then click **Save**.
4. Wait about a minute. Your site will be live at
   `https://<your-username>.github.io/formula-e-cooling/`

## View it locally

Double-click `index.html` to open it in a browser (it needs internet access to load the 3D library).
