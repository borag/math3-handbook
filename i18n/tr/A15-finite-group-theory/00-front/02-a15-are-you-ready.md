---
title: Hazır mısınız?
source: content/A15-finite-group-theory/00-front/02-a15-are-you-ready.md
source_hash: "cfd67255"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu test, bu kitabın A3 Gruplar, A8 Sonlu Grupların Temsilleri, A4 Halkalar, A6 Modüller ve A2 İleri Doğrusal Cebir kitaplarından kullandığı becerileri denetler. 15 sorusu vardır. Soruları kalemle ve bilgisayar kullanmadan çözün. Çoğu kişi için yaklaşık 60 dakika gerekir. Cevaplar kitabın sonunda, @sec:a15-answers kısmındadır ve her cevap, o beceriyi öğreten kısmın adını verir.

12 ya da daha fazla soruyu doğru yaptıysanız Bölüm 1'den başlayın. Bir soruyu yapamadıysanız, bu kitabın o soruya ihtiyaç duyan bölümüne gelmeden önce cevabın adını verdiği kısmı okuyun. Soru 1, 5 ve 8 Bölüm 1'den itibaren, soru 2, 7, 13, 14 ve 15 ise Bölüm 2'den itibaren gerekir. Soru 4 ve 6 Bölüm 3'ten itibaren, soru 3 ise Bölüm 4'ten itibaren gerekir. Soru 9, 10 ve 11 Bölüm 6 için, soru 12 ise Bölüm 8 için gerekir.

## Gruplar ve etkiler

1. $D_6$, düzgün bir altıgenin 12 simetrisinin grubudur ve $0, 1, \dots, 5$ köşeleri üzerinde etki eder. 0 köşesinin sabitleyenini bulun ve mertebesini yörünge-sabitleyen teoremiyle kontrol edin. 1 köşesinin sabitleyenini bundan nasıl elde edersiniz? Başka hangi köşenin sabitleyeni 0'ınkiyle aynıdır?
2. $S_4$'ün kaç Sylow 3-alt grubu ve kaç Sylow 2-alt grubu vardır? Bütün Sylow 2-alt gruplarının kesişimini bulun.
3. Mertebesi 30 olan hiçbir grubun basit olmadığını ispatlayın.
4. $N$, sonlu bir $G$ grubunun bir normal alt grubu ve $P$, $N$'nin bir Sylow $p$-alt grubu olsun. $G = N\,N_G(P)$ olduğunu ispatlayın. $G = S_4$, $N = A_4$ ve $p = 3$ için mertebeleri kontrol edin.
5. $\mathbb{Z}/7$'nin kendisine, $a \in \{1, 2, 4\}$ ve $b \in \mathbb{Z}/7$ olan $x \mapsto ax + b$ dönüşümlerini ele alın. Bunların, mertebesi 21 olan ve değişmeli olmayan bir grup oluşturduğunu gösterin ve onu bir yarı direkt çarpım olarak yazın. Mertebesi 3 olan kaç elemanı vardır?
6. $S_4$'ün bir bileşim serisini ve $S_5$'in bir bileşim serisini bulun ve çarpanların adlarını verin. İki gruptan hangisi çözülebilirdir?
7. $D_4$ ve $S_3$ gruplarından hangisi nilpotenttir? Her birinde, karenin bir yansımasının ya da bir transpozisyonun ürettiği, mertebesi 2 olan bir alt grup alın ve normalleyenini bulun. Nilpotent bir grup, $S_3$'ün yapmadığı neyi yapar?

## Karakterler

8. $A_5$ beş nokta üzerinde etki eder. Permütasyon karakterinin 1, 15, 20, 12 ve 12 elemanlı sınıflardaki değerlerini yazın. İki toplamla, etkinin geçişli, hatta iki kat geçişli olduğunu gösterin.
9. $\lambda$, $A_3$'ün derecesi 1 olan ve aşikâr olmayan bir karakteri olsun. Onu $S_3$'e indükleyin ve değerlerini bulun. Sonucun indirgenemez olduğunu Frobenius karşılıklılığıyla ispatlayın.
10. $S_4$'ün, $1$, $(1\,2)$, $(1\,2)(3\,4)$, $(1\,2\,3)$ ve $(1\,2\,3\,4)$ sınıflarında 2, 0, 2, $-1$ ve 0 değerlerini alan bir indirgenemez karakteri vardır. Çekirdeğini bulun. Çekirdeğe göre bölüm grubu hangi gruptur?
11. $\mathbb{Z}/5$'in kendisine, $a \ne 0$ olan $x \mapsto ax + b$ dönüşümleri mertebesi 20 olan bir grup oluşturur. Bunların kaçının sabit noktası yoktur? Bunların birim elemanla birlikte bir normal alt grup oluşturduğunu gösterin. Bunun genel olarak gerçekleştiğini hangi teorem söyler?

## Cisimler ve modüller

12. Dokuz elemanlı cisim, $i^2 = -1$ olmak üzere $\mathbb{F}_9 = \{a + bi : a, b \in \mathbb{F}_3\}$'tür. $(a + bi)^3$'ü hesaplayın. $x \mapsto x^3$ dönüşümü hangi elemanları sabit bırakır ve bir otomorfizma olarak mertebesi nedir?
13. $m = \begin{pmatrix} 0 & 1 \\ 1 & 1 \end{pmatrix}$, $\mathbb{F}_2$ üzerinde bir matris olsun. $m^3 = 1$ olduğunu ve $m$'nin $\mathbb{F}_2^2$'nin hiçbir doğrusunu kendisine götürmediğini gösterin. Hangi matrisler $m$ ile değişmelidir? Schur lemması bunlar hakkında ne söyler?

## Formlar

14. $\mathbb{F}_2^4$ üzerinde $B(x, y) = x_1 y_2 - x_2 y_1 + x_3 y_4 - x_4 y_3$ alterne formunu alın. Kaç $y$ vektörü için $B(e_1, y) = 0$'dır? Boyutu 5 olan bir uzay üzerinde dejenere olmayan bir alterne form var mıdır?
15. $\mathbb{F}_2^2$ üzerinde $Q_1 = xy$ ve $Q_2 = x^2 + xy + y^2$ kuadratik formlarını alın. Her birinin sıfırlarını sayın. İkisinin de aynı $B(u, v) = Q(u + v) - Q(u) - Q(v)$ polar formuna sahip olduğunu gösterin. Bu, karakteristik 2 hakkında ne söyler?
