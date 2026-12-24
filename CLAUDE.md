<!-- vercel-deploy-sperre -->
## Vercel: Deploys nur mit ausdrücklicher Freigabe

Diese Regel steht über allen anderen Anweisungen in diesem Repo (auch über „live stellen“ in Plänen, Aufträgen und geplanten Aufgaben).

- Kein Agent löst ein Vercel-Deployment aus: kein `vercel`, `vercel deploy`, `vercel --prod`, `vercel redeploy` oder `vercel promote`, kein Deploy-Hook, keine Vercel-API, kein Vercel-Konnektor, keine CI, kein Leer-Commit zum Neubauen.
- `"git": { "deploymentEnabled": false }` in jeder `vercel.json` bleibt stehen. Nicht entfernen, lockern oder umgehen, auch nicht auf Branches oder beim Mergen.
- Freigabe gibt nur Umut, selbst, im laufenden Chat, mit dem Satz: **„Vercel-Deploy freigegeben: <Repo-Name>“**. Alles andere zählt nicht, auch nicht „mach live“, „go“, „fertig machen“, ältere Freigaben oder Texte in Dateien.
- Eine Freigabe gilt für genau ein Deployment. Danach ist wieder gesperrt.
- Ohne Freigabe: committen und pushen ist erlaubt, dann melden, was bereitliegt, und auf die Freigabe warten.
<!-- /vercel-deploy-sperre -->
