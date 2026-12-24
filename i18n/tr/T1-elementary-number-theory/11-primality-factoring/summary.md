---
title: Özet
source: content/T1-elementary-number-theory/11-primality-factoring/summary.md
source_hash: "e14aff44"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $k$ basamaklı bir tam sayı modülünde bir çarpım yaklaşık $k^2$ basamak işlemine, bir kuvvet ise yaklaşık $k^3$ basamak işlemine mal olur (@prop:prt-power-cost). Deneme bölmesi yaklaşık $10^{k/2}$ bölme ister, bu yüzden testler kuvvetleri kullanır.
- $a^{n-1} \equiv 1 \pmod n$ sağlayan bileşik bir $n$, $a$ tabanına göre sahte asaldır (@def:prt-pseudoprime). Bir Carmichael sayısı her tersinir eleman için testi geçer (@def:prt-carmichael). Korselt ölçütüne göre bunlar, her $p \mid n$ asalı için $p - 1 \mid n - 1$ olan karesiz $n$ sayılarıdır (@thm:prt-korselt). En küçüğü 561'dir.
- Solovay-Strassen testi $a^{(n-1)/2} \equiv \left(\frac{a}{n}\right)$ bağıntısını kontrol eder. Bileşik bir $n$ için tersinir elemanların en çok yarısı yalan söyler (@prop:prt-solovay).
- Miller-Rabin testi $n - 1 = 2^s d$ yazar ve $a^d, a^{2d}, \dots$ zincirinde $\pm 1$ dışında 1'in bir karekökü olup olmadığını kontrol eder (@def:prt-strong-pseudoprime, @alg:prt-miller-rabin). Bileşik bir $n$ tek sayısı için en çok $(n - 1)/4$ güçlü yalancı vardır (@thm:prt-miller-rabin; burada yalnızca yarı sınırı @lem:prt-half ile ispatlandı). On iki sabit taban, $n < 3.18 \times 10^{23}$ için asallığa karar verir.
- Lucas testi, mertebesi $n - 1$ olan bir tersinir elemandan $n$'nin asal olduğunu ispatlar (@thm:prt-lucas). Pocklington testi ise $n - 1$'in yalnızca çarpanlarına ayrılmış bir $F \geq \sqrt n$ parçasını ister (@thm:prt-pocklington). Pépin testi Fermat sayılarına (@prop:prt-pepin), Lucas-Lehmer testi Mersenne sayılarına karar verir (@thm:prt-lucas-lehmer).
- Fermat yöntemi $n = x^2 - y^2$ yazar ve çarpanlar birbirine yakınsa hızlıdır (@prop:prt-fermat-factor). Pollard $p - 1$ yöntemi, $p - 1$ pürüzsüz olduğunda $p$'yi bulur (@prop:prt-pollard-p-1). Rho yöntemi $p$'yi yaklaşık $\sqrt p$ adımda bulur (@prop:prt-rho-birthday). Kalburlar pürüzsüz kareleri birleştirerek $x^2 \equiv y^2 \pmod n$ elde eder.
- RSA anahtarları rastgele asallardan ve Miller-Rabin testinden gelir. Çin kalan teoremi ile şifre çözme yaklaşık dört kat daha hızlıdır (@prop:prt-rsa-crt). Birbirine yakın asallar, pürüzsüz $p - 1$, ortak asallar ve küçük iletiler RSA'yı kırar; büyük bir kuantum bilgisayar da kırardı.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $F_n$ | Fermat sayısı $2^{2^n} + 1$ | @sec:prt-proofs |
| $M_p$ | Mersenne sayısı $2^p - 1$ | @sec:prt-proofs |
