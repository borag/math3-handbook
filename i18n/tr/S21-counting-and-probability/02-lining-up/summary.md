---
title: Özet
source: content/S21-counting-and-probability/02-lining-up/summary.md
source_hash: "572d5364"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1. Bu bölümün başında on konuk $10! = 3\,628\,800$ farklı sırayla bir sıraya oturabiliyordu.
2. $n$ nesneli bir kümenin bir sıralaması, kümenin bütün nesnelerinin her biri yalnızca bir kez yer alacak biçimde yazıldığı bir listedir. $n! = n (n - 1) \cdots 2 \cdot 1$ tane sıralama vardır (@thm:pmn-orders).
3. Faktöriyel $n! = n \cdot (n - 1)!$ özelliğini sağlar ve $0! = 1$'dir (@prop:pmn-step). Faktöriyellerin bir bölümünü hesaplamadan önce ortak çarpanları sadeleştirin.
4. $n$ nesne arasından $k$ nesnenin bir permütasyonu, sıralı ve birbirinden farklı $k$ nesneden oluşan bir listedir. Bunlardan $n (n - 1) \cdots (n - k + 1) = \frac{n!}{(n - k)!}$ tane vardır (@thm:pmn-some). Permütasyonu yalnızca sıranın önemli olduğu durumlarda kullanın.
5. Birlikte kalması gereken nesneler bir blok oluşturur. Önce blokları sıralayın, sonra her bloğun içindeki nesneleri sıralayın.
6. $r$ çeşitten $n_1, \dots, n_r$ tane eş nesne varsa $\frac{n!}{n_1! \cdots n_r!}$ farklı sıralama vardır (@thm:pmn-repeats). BANANA kelimesinin 60 farklı sıralaması vardır. Eş nesnelere etiket verin, sayın ve bölün.
7. Yuvarlak bir masada $n$ kişinin $(n - 1)!$ oturma düzeni vardır (@thm:pmn-circle). Bir kişiyi sabitleyin ve diğerlerini sıralayın.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $n!$ | $n$ faktöriyel, $n (n - 1) \cdots 2 \cdot 1$ çarpımı; $0! = 1$ | @sec:pmn-factorial |
