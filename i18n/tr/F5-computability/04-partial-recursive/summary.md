---
title: Özet
source: content/F5-computability/04-partial-recursive/summary.md
source_hash: "51f31f5a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Minimizasyon $\mu y \, [\, f(x, y) = 0 \,]$, önceki her değer tanımlı olmak koşuluyla, $f(x, y) = 0$ olan en küçük $y$'dir. Böyle bir $y$ yoksa ya da arama önce tanımsız bir değerle karşılaşırsa tanımsızdır (@def:murec-minimization, @fig:murec-search). Tanımsız değerleri atlayan bir arama durma problemine karar verirdi.
- Kısmi özyinelemeli fonksiyonlar, başlangıç fonksiyonlarından bileşke, ilkel özyineleme ve minimizasyonla, @prop:murec-composition-partial içindeki tanım kümeleriyle kurulur (@def:murec-partial-recursive). Tam olanlar tam özyinelemeli fonksiyonlardır. Bu sınıf ilkel özyinelemeli fonksiyonlardan daha geniştir, çünkü Ackermann-Péter fonksiyonunu içerir (@def:murec-total-recursive). Artan fonksiyonların tersleri ve karşı örnek aramaları buna örnektir (@prop:murec-inverse, @eq:murec-goldbach). Çağrı bütçeli bir değerlendirici ya değeri ya da “şimdilik tanımsız” sonucunu verir ve hiçbir bütçe ikisini birbirinden ayıramaz (@alg:murec-eval).
- Bir derleyici her terimi bir yazmaç programına çevirir: bileşkeyi çağrılara, özyinelemeyi sayaçlı bir döngüye, minimizasyonu $0$'ı test eden bir döngüye (@alg:murec-compile, @thm:murec-recursive-computable, @fig:murec-compile). Programlar doğrudur ve uzundur.
- Yazmaç programlarının konfigürasyonları ve çalışmaları sayılarla kodlanır (@eq:murec-config-code, @fig:murec-coding). Bir adım ilkel özyinelemelidir (@lem:murec-set, @thm:murec-step-primitive). Kleene'nin $T_k(e, x, s)$ yüklemi, yani “$s$, $P_e$ programının $x$ üzerindeki duran çalışmasıdır” yüklemi de öyledir, çıktı fonksiyonu $U$ ile birlikte (@def:murec-t-predicate, @alg:murec-t-predicate, @fig:murec-t-predicate).
- Kleene normal biçimi: $\varphi^{(k)}_e(x) \simeq U(\mu s \, [\, T_k(e, x, s) \,])$. Bu yüzden her hesaplanabilir fonksiyon kısmi özyinelemelidir ve tek bir arama yeter (@thm:murec-normal-form, @fig:murec-normal-form, @prop:murec-one-mu).
- Yazmaç makineleri, Turing makineleri ve kısmi özyinelemeli fonksiyonlar aynı kısmi fonksiyonları hesaplar (@thm:murec-equivalence, @fig:murec-opening). Kodlar sonucu dizgilere, tam sayılara ve listelere taşır (@prop:murec-strings).
- Church-Turing tezi, bir algoritmanın hesapladığı fonksiyonların bunlar olduğunu söyler (@def:murec-church-turing). Tez, modellerin uyuşmasına, Turing'in çözümlemesine ve Gandy'nin ilkelerine dayanır (@fig:murec-thesis, @fig:murec-gandy). Fizik ya da hız hakkında bir şey söylemez ve cilt onu, bir programın yazılabileceğine dair bir söz olarak kullanır.
- Mathlib aynı teoriyi içerir: `Nat.rfind`, `Nat.Partrec`, `eval` ile `Nat.Partrec.Code` kodları ve ilkel özyinelemeli olan, bütçeli değerlendirici `evaln` (@fig:murec-code-tree).

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mu y \, [\, f(x, y) = 0 \,]$ | $f(x, y) = 0$ olan ve her $z < y$ için $f(x, z)$ tanımlı olan en küçük $y$; yoksa tanımsız | @sec:murec-minimization |
| $\operatorname{Mu}(f)$ | $f$'nin minimizasyonunun terimi | @sec:murec-partial |
| $\ulcorner c \urcorner$ | bir yazmaç programının $c$ konfigürasyonunun kodu | @sec:murec-from-machines |
| $\operatorname{set}(z, i, a)$ | $i$. elemanı $a$ ile değiştirilmiş $z$ kodu | @sec:murec-from-machines |
| $\operatorname{rep}(v, n)$ | $v$'nin $n$ kopyasının kodu | @sec:murec-from-machines |
| $\operatorname{init}_k(e, x)$ | $e$ programının $x$ üzerindeki çalışmasının ilk konfigürasyonunun kodu | @sec:murec-from-machines |
| $\operatorname{step}(e, c)$ | kodu $c$ olan konfigürasyondan sonra gelen konfigürasyonun kodu | @sec:murec-from-machines |
| $\operatorname{Halt}(e, c)$ | kodu $c$ olan konfigürasyon durma konfigürasyonudur | @sec:murec-from-machines |
| $T_k(e, x, s)$ | Kleene T yüklemi: $s$, $e$ programının $k$ argümanlı $x$ üzerindeki duran çalışmasını kodlar | @sec:murec-from-machines |
| $U(s)$ | çıktı fonksiyonu, $s$ içinde kodlanan son konfigürasyonda $R_0$'ın içeriği | @sec:murec-from-machines |
| $\zeta(n)$ | $n$ tam sayısının kodu; $n \ge 0$ için $2n$, $n < 0$ için $-2n - 1$ | @sec:murec-equivalence |
