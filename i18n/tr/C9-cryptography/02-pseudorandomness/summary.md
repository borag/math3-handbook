---
title: Özet
source: content/C9-cryptography/02-pseudorandomness/summary.md
source_hash: "8f6da939"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Doğrusal üreteçler öngörülebilir: $n$ mertebeli bir doğrusal indirgeme bağıntısının $2n$ terimi sonraki bütün terimleri verir (@prop:owfn-linear-fails). Güvenli bir sözde rastgele üreteç, hiçbir verimli ayırt edicinin düzgün dağılımdan ayırt edemediği bir üreteçtir (@def:owfn-prg).
- Tek yönlü bir fonksiyonun hesaplanması kolay, rastgele girdilerde tersinin bulunması zordur (@def:owfn-one-way). Kare alma, $p \equiv q \equiv 3 \pmod 4$ olan $N = pq$ modülünde kareleri permüte eder (@prop:owfn-squares).
- $f$ tek yönlü olduğunda $\langle x, r \rangle$ biti $(f(x), r)$ için bir çekirdek bittir (@thm:owfn-goldreich-levin). Kod çözücü $\ell$ çarpımı tahmin eder ve ikişerli bağımsız $2^\ell - 1$ kelime kullanır (@alg:owfn-goldreich-levin).
- Çekirdek biti olan tek yönlü bir permütasyon, bir bit daha veren bir üreteç verir (@thm:owfn-prg-permutation) ve $\ell$ adımlı bir zincir, $\ell$ kayıpla $\ell$ bit daha verir (@prop:owfn-stretch).
- Bir üreteç ancak ve ancak hiçbir verimli öngörücü sonraki biti bulamıyorsa güvenlidir; kayıp $\ell$'dir (@thm:owfn-next-bit).
- Blum-Blum-Shub üreteci, $N$ modülünde art arda alınan karelerin düşük bitlerini çıktı olarak verir (@def:owfn-bbs) ve bir öngörücü $J_N$'de karelere karar verirdi (@prop:owfn-bbs).
- GGM ağacı, girdisini iki katına çıkaran bir üreteci, $qn$ kayıpla, $n$ bitlik kelimeler üzerinde sözde rastgele bir fonksiyona dönüştürür (@thm:owfn-ggm). Bütün girdilerin uzunluğu aynı olmalıdır.
- $N$ nokta üzerinde rastgele bir permütasyon ile rastgele bir fonksiyon, $q$ sorgudan sonra en çok $q(q-1)/(2N)$ kadar farklıdır (@lem:owfn-switching).
- Bir Feistel turu her tur fonksiyonu için birebir örtendir (@prop:owfn-feistel). Bir ve iki tur başarısız olur (@prop:owfn-two-rounds), bağımsız sözde rastgele fonksiyonlarla üç tur ise sözde rastgele bir permütasyon verir (@thm:owfn-luby-rackoff).
- Tek yönlü fonksiyonlar, güvenli üreteçler, sözde rastgele fonksiyonlar ve sözde rastgele permütasyonlar varsayım olarak denktir (@sec:owfn-luby-rackoff). Bir ok, @prop:owfn-hill, ispatsız ifade edilir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $G$ | $\lambda$ bitlik bir tohumu $\ell(\lambda)$ bite uzatan sözde rastgele bir üreteç | @sec:owfn-opening |
| $\ell$ | bir üretecin uzatması, yani $\lambda$ bitlik bir tohum için çıktısının uzunluğu | @sec:owfn-opening |
| $\mathcal{D}$ | bir ayırt edici, yani bir örnek gören ve bir bit döndüren bir algoritma | @sec:owfn-opening |
| $Q_N$ | $N$ modülünde tersinir elemanların karelerinin kümesi | @sec:owfn-one-way |
| $\langle x, r \rangle$ | $n$ bitlik iki kelimenin 2 modülünde iç çarpımı | @sec:owfn-hard-core |
| $\mathcal{P}$ | bir öngörücü, yani sonraki bit testinin saldırganı | @sec:owfn-next-bit |
| $J_N$ | $N$ modülünde, Jacobi sembolü 1 olan tersinir elemanların kümesi | @sec:owfn-next-bit |
| $F_k$ | $k$ anahtarlı $F$ fonksiyonu, $n$ bitlik kelimelerden $m$ bitlik kelimelere bir dönüşüm | @sec:owfn-functions |
| $\Phi_f$ | tur fonksiyonu $f$ olan $(L, R) \mapsto (R, L \oplus f(R))$ Feistel turu | @sec:owfn-permutations |
