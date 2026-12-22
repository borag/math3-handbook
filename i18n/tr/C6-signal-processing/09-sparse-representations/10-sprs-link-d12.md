---
title: "NP-zor problemler"
source: content/C6-signal-processing/09-sparse-representations/10-sprs-link-d12.md
source_hash: "544ecf27"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:sprs-hardness kısmını D12'nin diline çeviriyoruz.

## Seyrek çözümler ve NP-zorluk {#sec:sprs-d12-link link=D12}

*Seyrek çözüm* karar problemini ele alın. Girdi, elemanları tam sayı olan bir $B$ matrisi ve bir $y$ vektörü ile bir $k$ sayısıdır. Soru, $Bx = y$'nin $\lVert x \rVert_0 \le k$ olan rasyonel bir $x$ çözümünün olup olmadığıdır.

@prop:sprs-exact-cover, üçlülerle tam örtüden bu probleme bir [[polynomial-time-reduction|polinom zamanlı indirgemedir]] (@def:npc-reduction). Dönüşüm, $3q$ elemanlı bir kümeyi ve $N$ üçlünün bir listesini $B$ matrisine, $\mathbf{1}$ vektörüne ve $k = q$'ya gönderir. $3qN$ eleman yazar, dolayısıyla polinom zamanda çalışır.

Üçlülerle tam örtü [[np-complete|NP-tamdır]] (@def:npc-complete). Her üçlünün, $q$ elemanlı üç ayrık kümenin her birinden bir eleman aldığı *3 boyutlu eşleme* problemini içerir. O problem, D12'nin @sec:ckl-karp kısmında betimlediği, Karp'ın listesindeki [@karp1972] $21$ problemden biridir. Demek ki *seyrek çözüm* [[np-hard|NP-zordur]].

Problem NP'dedir de. Bir sertifika, $k$ sütunluk bir $S$ kümesidir. Gauss yok etmesi $B_S u = y$'nin bir çözümünün olup olmadığına polinom zamanda karar verir, çünkü yok etmedeki sayılar minörlerin oranlarıdır ve fazla uzamaz. Demek ki problem NP-tamdır.

Natarajan zorluğu bir hatalı biçimde ispatladı: $\lVert Bx - y \rVert \le \varepsilon$ ile en küçük $\lVert x \rVert_0$'ı bulun [@natarajan1995]. P $\ne$ NP ise hiçbir polinom zamanlı yöntem problemi bütün girdiler için çözmez. Bu, @thm:sprs-pursuit ve @thm:sprs-basis-pursuit ile çelişmez. Onlar eşevreliliği küçük olan bir sözlük gerektirir. $B$ matrisi için, iki ortak elemanı olan iki üçlünün sütunlarının çarpımı ölçeklemeden sonra $\frac23$'tür, dolayısıyla $\frac12(1 + \frac1\mu) \le \frac54$'tür.

::: check chk:sprs-link-d12
1. $\{1,2,3\}, \{3,4,5\}, \{4,5,6\}$ listesinin indirgeme altındaki görüntüsü nedir?
2. İndirgeme, $k = 3$ gibi sabit tutulan bir $k$ için neden hiçbir şey göstermez?
3. Bir listenin bütün üçlülerinin ikişer ikişer en çok bir ortak elemanı vardır ve içlerinden ikisinin tek bir ortak elemanı vardır. Ölçeklenmiş matris için $\mu$ nedir ve teoremler hangi $k$'ye kadar uygulanır?
:::
