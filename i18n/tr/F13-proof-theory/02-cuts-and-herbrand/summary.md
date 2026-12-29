---
title: Özet
source: content/F13-proof-theory/02-cuts-and-herbrand/summary.md
source_hash: "93b23189"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir sekuent, değilleme normal biçimindeki formüllerin sonlu bir kümesidir ve bunların tikel evetlemesinin yerini tutar. Değilleme, formüller üzerinde bir işlemdir. Hesabın altı kuralı vardır: aksiyom, ve, veya, her, vardır ve kesme (@def:focl-calculus). Bir aksiyom, literalleri birlikte geçerli olan bir sekuenttir ve bunu kongrüans kapanışı kontrol eder (@lem:focl-axioms).
- Zayıflatma, yerine koyma ve $\wedge$, $\vee$ ile $\forall$ kurallarının terslenmesi ne yükseklik sınırını ne kesme rankı sınırını değiştirir (@lem:focl-inversion). Hesap, eşitlikle birlikte, doğal çıkarımın türettiklerini türetir (@prop:focl-equivalent) ve tamdır (@cor:focl-complete).
- Yükseklikleri $a$ ve $b$, kesme formülünün rankı $\rho$ olan iki türetim, daha küçük ranklı kesmeleri olan $a + b$ yüksekliğinde bir türetim verir (@lem:focl-reduction). Dolayısıyla bütün kesmeler gidebilir ve kesme rankı $\rho$ iken $d$ yüksekliği en çok $2_\rho(d)$ olur (@thm:focl-cut-elimination). Kesmeler olmadan yalnızca son sekuentin alt formülleri geçer (@cor:focl-subformula).
- $\exists \vec x \, A$ evrensel aksiyomlardan çıkıyorsa $A$'nın ve aksiyomların sonlu sayıda kapalı örneği yeter ve terimler her kesmesiz türetimde durur (@thm:focl-herbrand). Bir arama onları bulur, ama hiçbir hesaplanabilir fonksiyon derinliklerini sınırlamaz (@prop:focl-no-bound).
- Herbrand normal biçimi, bir prenex cümlede evrensel niceleyicilerin yerine yeni fonksiyon sembolleri koyar. Cümle ancak ve ancak Herbrand normal biçimi türetilebilirse türetilebilir (@thm:focl-herbrand-general). Eşitlik yoksa bir program örnekleri yeniden bir türetime çevirir (@prop:focl-herbrand-finite).
- Skolem fonksiyonları, aksiyomlarıyla birlikte korunumlu bir genişleme verir (@thm:focl-skolem-conservative). İspat modeller kullanır. Aksiyom şemaları yeni sembollere genişletilmemelidir.
- Prenex formüllerden oluşan türetilebilir bir kümenin, bütün niceleyici adımları niceleyicisiz tek bir sekuentin altında duran bir türetimi vardır (@thm:focl-midsequent).
- Fonksiyon sembolü ve eşitlik yoksa, $A \to B$'nin kesmesiz bir türetiminden ortak dilde bir ara formül okunur (@thm:focl-interpolation).
- $G_k$ sekuentlerinin, yüksekliği en çok $8k + 11$ olan tek kesmeli türetimleri vardır ve her kesmesiz türetim bir aksiyomun en az $2_k$ örneğine ihtiyaç duyar (@thm:focl-lower-bound). Dolayısıyla üstellerin hiçbir sabit sayısı kesme elemesinin bedelini sınırlamaz (@cor:focl-no-fixed-tower).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\neg A$ | değilleme normal biçimindeki formüller üzerinde bir işlem olarak $A$'nın değillemesi | @sec:focl-calculus |
| $A[t/x]$ | serbest $x$ değişkeninin yerine $t$ terimi konmuş $A$ formülü | @sec:focl-calculus |
| $\operatorname{rk}(A)$ | $A$'nın rankı, $\wedge$, $\vee$, $\forall$, $\exists$ sembollerinin derinliği | @sec:focl-calculus |
| $\vdash^{a}_{\rho} \Gamma$ | $\Gamma$'nın, yüksekliği en çok $a$ olan ve kesme formüllerinin rankı $\rho$'dan küçük olan bir türetimi vardır | @sec:focl-calculus |
| $2_k$ | $k$ tane ikinin kulesi; $2_k(d)$'nin tepesinde $d$ vardır ve $2_k = 2_k(1)$ | @sec:focl-elimination |
| $A^H$ | $A$'nın Herbrand normal biçimi; $\Gamma^H$, $\Gamma$'daki bütün cümlelerin biçimlerini içerir | @sec:focl-skolem |
| $T^S$ | $T$'nin, her $\exists y \, \varphi$ formülü için bir $f_\varphi$ sembolü olan Skolemleştirmesi | @sec:focl-skolem |
