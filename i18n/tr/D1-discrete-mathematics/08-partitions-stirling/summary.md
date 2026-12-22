---
title: Özet
source: content/D1-discrete-mathematics/08-partitions-stirling/summary.md
source_hash: "e4ca51a3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $[n]$ kümesinin $k$ bloklu bir bölüntüsü, $[n]$ kümesini sırası olmayan, boş olmayan $k$ kümeye ayırır (@def:set-partition). Bunların sayısı ikinci tür Stirling sayısı $S(n, k)$'dir (@def:stirling-second) ve $S(n, k) = k \, S(n - 1, k) + S(n - 1, k - 1)$ olur (@thm:stirling-second-recurrence). $[n]$ kümesinden $[k]$ kümesi üzerine örten fonksiyonların sayısı $k! \, S(n, k)$'dir.
- Kuvvetler, bu sayılarla azalan faktöriyellere dönüşür: $x^n = \sum_k S(n, k) \, x^{\underline{k}}$ (@prop:powers-by-falling-factorials). Hokey sopası özdeşliğiyle birlikte bu, kuvvetlerin toplamlarını verir.
- Bell sayısı $B_n$, $[n]$ kümesinin bütün bölüntülerini ve dolayısıyla $[n]$ üzerindeki bütün denklik bağıntılarını sayar (@def:bell-number). Bu sayı $B_{n+1} = \sum_k \binom{n}{k} B_k$ özdeşliğini sağlar (@prop:ptn-bell-recurrence) ve Bell üçgeni onu yalnızca toplamalarla hesaplar (@prop:ptn-bell-triangle).
- Sonlu bir kümenin her permütasyonu kümeyi devirlere ayırır ve devir ayrışımı, devirlerin sırası ile devirlerin döndürülmesi farkıyla tektir (@def:cycle-decomposition, @thm:cycle-decomposition-unique). Devirlerin uzunlukları devir tipini, yani $n$ sayısının bir tam sayı bölüntüsünü oluşturur.
- Birinci tür Stirling sayısı $c(n, k)$, $[n]$ kümesinin $k$ devirli permütasyonlarını sayar (@def:stirling-first). Bu sayı $c(n, k) = (n - 1) \, c(n - 1, k) + c(n - 1, k - 1)$ özdeşliğini sağlar (@thm:stirling-first-recurrence) ve satırların toplamı $n!$ eder.
- Artan faktöriyel $x^{\overline{n}} = x (x + 1) \cdots (x + n - 1)$ (@def:rising-factorial), $\sum_k c(n, k) \, x^k$ olarak açılır (@prop:ptn-rising-expansion). İşaretlerle birlikte iki tür Stirling sayısı birbirinin tersidir (@rem:ptn-two-kinds).
- $n$ sayısının tam olarak $k$ parçalı bölüntülerinin sayısı $p_k(n)$'dir ve $p_k(n) = p_{k-1}(n - 1) + p_k(n - k)$ olur (@prop:ptn-parts-recurrence). Eşlenik bölüntü $\lambda'$, Ferrers diyagramını yansıtır (@def:conjugate-partition). Eşlenik alma, parça sayısı ile en büyük parçayı birbiriyle değiştiren bir birebir eşlemedir (@thm:conjugate-partition).
- $k$ top ve $n$ özdeş kutu olduğunda sayılar $S(k, n)$, $\sum_{j \le n} S(k, j)$, $p_n(k)$ ve $\sum_{j \le n} p_j(k)$'dir (@prop:ptn-identical-boxes). Bunlar on iki katlı yolu tamamlar. Etiketli kutular için bir sayımı yalnızca her yerleştirme $n!$ fonksiyondan geliyorsa $n!$ ile bölün (@pit:ptn-divide).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $S(n, k)$ | ikinci tür Stirling sayısı, $n$ elemanlı bir kümenin $k$ bloğa bölüntülerinin sayısı, S(n, k) olarak | @sec:set-partitions |
| $B_n$ | Bell sayısı, $n$ elemanlı bir kümenin bölüntülerinin sayısı | @sec:bell-numbers |
| $c(n, k)$ | $[n]$ kümesinin $k$ devirli permütasyonlarının sayısı, c(n, k) olarak | @sec:permutation-cycles |
| $x^{\overline{n}}$ | artan faktöriyel, x, x + 1 diye x + n - 1'e kadar giden $n$ çarpanın çarpımı | @sec:permutation-cycles |
| $p_k(n)$ | $n$ sayısının tam olarak $k$ parçalı bölüntülerinin sayısı | @sec:partitions-by-parts |
| $\lambda'$ | $\lambda$ bölüntüsünün eşleniği | @sec:partitions-by-parts |
