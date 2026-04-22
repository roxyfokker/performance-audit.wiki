### Bevindingen

De resultaten zijn inderdaat grofweg hetzelfde bij de lighthouse test en de pagespeed test als er wel kleine verschillen zijn komt dat door andere netwerkomstandigheden op het moment van testen. Het grote verschil tussen de lab-data en de CrUX-data is dat Lighthouse een nep-situatie simuleert. Hij doet alsof je een slechte telefoon hebt met een trage 4G verbinding en geen cache. Daardoor komen er slechte scores uit, zoals een LCP van 21,4 seconden op mobile.
De CrUX-data laat zien hoe echte gebruikers de site ervaren. Die hebben meestal een snellere telefoon, een betere verbinding en hebben de site al eens eerder bezocht waardoor dingen al gecached zijn. Daardoor is de LCP bij echte gebruikers maar 0,8 seconden, terwijl Lighthouse 21,4 seconden mat.
Kortom: Lighthouse laat het slechtst mogelijke scenario zien, CrUX laat de werkelijke ervaring zien.


mobile
<img width="960" height="772" alt="image" src="https://github.com/user-attachments/assets/cc7fa9c4-8e53-4af4-bda7-2f6a5b44ca9e" />
<img width="946" height="734" alt="image" src="https://github.com/user-attachments/assets/eec52504-0456-4756-868a-f5b703e5493f" />

desktop
<img width="960" height="772" alt="image" src="https://github.com/user-attachments/assets/74955e51-6b8e-45ad-b1c7-79a7bfcf0793" />
<img width="947" height="743" alt="image" src="https://github.com/user-attachments/assets/9a12b9d5-a162-466d-941f-146c0be86803" />
