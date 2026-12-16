# WinRepairKit Wiki (Română)

Trusă de reparare gratuită și open-source pentru Windows 10 / 11, scrisă în Rust. [English](Home) | Română

## Pornire rapidă
1. Descarcă `WinRepairKit.exe` din [ultimul release](https://github.com/RaulCapelaru/WinRepairKit/releases/latest).
2. Rulează-l (cere drepturi de Administrator).
3. Alege o acțiune, apasă **Run**, așteaptă 100%, repornește dacă ți se cere.

## Ce acțiune aleg?
| Situație | Acțiune |
| --- | --- |
| Doar verific, nu modific nimic | Scanare rapidă |
| Windows instabil, erori, fișiere corupte | Reparare completă |
| Repararea completă n-a ajutat, spațiu puțin | Reparare + curățare |
| Windows Update nu merge sau e blocat | Resetare Windows Update |
| Fără internet, erori DNS sau de conexiune | Resetare rețea |

## Întrebări frecvente
**E sigură?** Rulează doar unelte Windows incluse (DISM, SFC, CHKDSK, net, netsh). Înainte de reparații se creează un punct de restaurare.

**Unde sunt log-urile?** În `Desktop\WinRepairKit_Logs`.

**SmartScreen mă avertizează.** Aplicația nu e semnată. Apasă *More info*, apoi *Run anyway*. Verifică fișierul cu `certutil -hashfile WinRepairKit.exe SHA256` și compară cu `SHA256SUMS.txt` din release.

**Progresul pare blocat la 20% sau 62%.** E normal la DISM, așteaptă.

**Eroare DISM 0x800f081f.** Fișierele sursă nu au fost găsite. Conectează-te la internet sau montează un ISO Windows și rulează `DISM /Online /Cleanup-Image /RestoreHealth /Source:WIM:D:\sources\install.wim:1 /LimitAccess`.

**SFC spune că nu a putut repara unele fișiere.** Rulează din nou Repararea completă, apoi citește `SFC_details_*.txt` din folderul de log-uri.

**Punctul de restaurare a fost omis.** Windows permite unul la 24 de ore, repararea continuă oricum.

## Linkuri
- [Cod sursă și README](https://github.com/RaulCapelaru/WinRepairKit/blob/main/README.ro.md)
- [Raportează o problemă](https://github.com/RaulCapelaru/WinRepairKit/issues)
- [Susține pe Ko-fi](https://ko-fi.com/raulcapelaru)