# Ko Thet Solar — TODO

## Corporate marketing site

- [x] Build a corporate website for Ko Thet, a commercial solar installer in Myanmar, founded in 2024 with 100+ solar projects installed across residential, commercial, shop, warehouse, and school sites.
- [x] Add a thin utility bar with Customer portal, Support, Careers, and phone number.
- [x] Add main-menu dropdowns for Solutions (Rooftop Solar, Carports, Battery Storage, Operations & Maintenance), Industries, Projects, Financing, and About, plus a “Get an estimate” button.
- [x] Add a full-width hero with a real-looking aerial warehouse roof covered in solar panels, a short left-aligned headline, and two buttons.
- [x] Add a white panel overlapping the bottom of the hero titled “Estimate your savings” with building address, building type, and average monthly bill inputs.
- [x] Add sections for solutions, industries, company figures, three project case studies with client, size in kW, and yearly savings, financing options, dated news, and a dense footer with offices, licences, and legal links.
- [x] Keep the visual system white with deep green `#0F3D2E`, amber `#F2A900` for actions, IBM Plex Sans, square corners, thin dividers, real-looking installation/crew photography, no gradients, glowing suns, icons in circles, or emoji.

## Estimate and lead flow

- [x] Make the estimate panel open `/estimate`.
- [x] On `/estimate`, show a satellite view for the address using the platform Maps proxy.
- [x] Show an estimate of system size, yearly savings, and payback.
- [x] Add “Request a site assessment” fields for name, company, role, work email, phone, and consent.
- [x] Save each lead with address, estimate, and UTM source in the managed database.
- [x] Notify the owner when a lead is submitted; notification failure must not discard the lead.
- [x] Provide an owner-only `/admin` table with CSV export.

## Quality and project delivery

- [x] Serve all routes from `public/manus-routes.json` and keep route declarations synchronized with source.
- [x] Use real Manus OAuth/session authorization for owner-only admin procedures; do not simulate a preview user.
- [x] Declare the platform-managed development command through `webdev.config` and verify the app responds on the configured port.
- [x] Run type diagnostics and `pnpm check` / `pnpm build`; fix actionable issues before checkpointing.
