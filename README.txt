បញ្ជីលុយ — MoneyDaily 1.0

របៀបដំឡើងលើ iPhone (PWA)
1. ពន្លាឯកសារ ZIP។ បង្កើត repository ថ្មីដាច់ដោយឡែកពីបញ្ជីចេញ–ចូល នៅ GitHub (ឧ. moneydaily)។
2. Upload index.html, manifest.webmanifest, sw.js, icon-192.png និង icon-512.png ទៅ root នៃ repository។ កុំ upload ឯកសារបម្រុងហិរញ្ញវត្ថុរបស់អ្នក។
3. នៅ Settings > Pages > Build and deployment ជ្រើស Deploy from a branch, main, / (root), Save។
4. បើក URL GitHub Pages របស់ repository នេះក្នុង Safari លើ iPhone។ បើក Share > Add to Home Screen (បើឃើញ Open as Web App សូមបើកវា) > Add។
5. បើកកម្មវិធីពី Home Screen ពេលមានអ៊ីនធឺណិតជាលើកដំបូង។ បន្ទាប់ពី service worker បានរក្សាឯកសារ app ទុក វាត្រូវបានរៀបចំឱ្យប្រើ offline។
6. ចូលការកំណត់ > កំណត់ប្រាក់ដើម ដើម្បីកត់ចំនួនលុយដែលអ្នកមាន។ បញ្ចូលចំណូល–ចំណាយតាមពេលវេលា។

ទិន្នន័យ:
- USD និង KHR ដាច់ដោយឡែក។ មិនមានការប្តូររូបិយប័ណ្ណស្វ័យប្រវត្តិទេ។
- រក្សាទុកក្នុង localStorage របស់ browser/web app; មិនមាន cloud sync ឬ bank connection។ មិនមែនជាទិន្នន័យដែលបាន encrypt ដោយ app ទេ។
- សូម backup JSON ទៅ Files ជាប្រចាំ។ ការលុប app, លុប website data ឬប្ដូរទូរស័ព្ទអាចបាត់ទិន្នន័យ។ Import នឹងជំនួសទិន្នន័យចាស់បន្ទាប់ពីបញ្ជាក់។
- ការនាំចេញ CSV សម្រាប់ Excel មិនមែនជា backup ដែលអាច restore ទេ។ ប្រើ JSON សម្រាប់ restore។
- កម្មវិធីនេះកត់ត្រាដោយដៃ មិនអាចអានសមតុល្យធនាគារពិតដោយស្វ័យប្រវត្តិទេ។
- មិនទាន់បានធ្វើតេស្តលើ iPhone ពិត។ សូមសាកល្បងចំណូល/ចំណាយតូចៗ និង offline មុនប្រើទិន្នន័យសំខាន់។
