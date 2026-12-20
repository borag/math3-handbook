---
title: Özet
source: content/T1-elementary-number-theory/01-integers-mod-n/summary.md
source_hash: "752faceb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $n$ modülünde bir tam kalan sistemi her sınıftan bir tam sayı içerir ve $\gcd(a, n) = 1$ ise $x \mapsto ax + b$ dönüşümü onu başka bir tam kalan sistemine taşır (@prop:zn-shift-scale). Sınıflar, toplamları ve çarpımlarıyla birlikte, F1'in $\mathbb{Z}_n$ ile gösterdiği $\mathbb{Z}/n\mathbb{Z}$'yi oluşturur.
- Sıfırdan farklı her $a$ sınıfı, $\gcd(a, n) = 1$ ise bir birimsel eleman, aksi hâlde bir sıfır bölendir (@prop:zn-unit-iff-coprime). $\varphi(n)$ tane birimsel eleman $(\mathbb{Z}/n\mathbb{Z})^{\times}$'i oluşturur; bu küme çarpma ve ters alma altında kapalıdır ve bir indirgenmiş kalan sistemini bir birimsel elemanla çarpmak onu permüte eder.
- $ax \equiv b \pmod n$ denkliğinin ancak ve ancak $d = \gcd(a, n)$ sayısı $b$'yi bölüyorsa bir çözümü vardır; bu durumda aralarında $n/d$ fark olan $d$ tane çözümü vardır (@thm:zn-linear-congruence).
- Aralarında asal $m$ ve $n$ için $x \mapsto (x \bmod m, x \bmod n)$ dönüşümü toplamları, çarpımları ve birimsel elemanları koruyan bire bir örten bir dönüşümdür (@thm:zn-crt-map). Bu yüzden kök sayıları $n$'nin asal kuvvetleri üzerinden çarpılır (@prop:zn-root-count). Herhangi modüller için $x \equiv a \pmod m$, $x \equiv b \pmod n$ sistemi ancak ve ancak $a \equiv b \pmod{\gcd(m, n)}$ ise çözülebilir (@prop:zn-crt-general).
- Bir asal modülünde $d$ dereceli bir polinomun en çok $d$ kökü vardır (@thm:zn-lagrange); 8 modülünde ise $x^2 \equiv 1$ denkliğinin dört kökü vardır. Buradan $x^{p-1} - 1 \equiv (x - 1) \cdots (x - p + 1)$ ve Wilson teoremi çıkar: $n \geq 2$ ancak ve ancak $(n - 1)! \equiv -1 \pmod n$ ise asaldır (@thm:zn-wilson).
- $p$ modülünde $p \nmid f'(a)$ koşulunu sağlayan bir $a$ kökü, her seferinde $p$ tabanında bir basamak eklenerek, her $p^k$ modülünde tek bir köke yükselir (@thm:zn-hensel, @alg:zn-hensel). $p \mid f'(a)$ ise bir kök ya $p$ köke yükselir ya da hiçbir köke yükselmez.
- Ardışık kare alma $a^e \bmod n$ değerini en çok $2 \log_2 e$ çarpımla hesaplar (@prop:zn-power-cost). Genişletilmiş Öklid algoritması tersleri verir (@alg:zn-inverse), Garner yöntemi de sistemleri modülleri birer birer ele alarak çözer (@alg:zn-crt). Go paketi `modarith` bu üçünü ve Hensel yükseltmesini gerçekler.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathbb{Z}/n\mathbb{Z}$ | $n$ modülünde tam sayılar, $n$ modülündeki kalan sınıfları toplamları ve çarpımlarıyla birlikte | @sec:zn-residues |
| $(\mathbb{Z}/n\mathbb{Z})^{\times}$ | $n$ modülündeki birimsel elemanlar, yani tersi olan sınıflar | @sec:zn-units |
