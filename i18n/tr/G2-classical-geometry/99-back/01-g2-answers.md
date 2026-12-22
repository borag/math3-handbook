---
title: Testin cevapları
source: content/G2-classical-geometry/99-back/01-g2-answers.md
source_hash: "be73e3ba"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Hazır mısınız?

Bunlar, kitabın başındaki @sec:g2-are-you-ready testinin cevaplarıdır. Her cevabın ardından parantez içinde, o beceriyi öğreten kısmın adı verilir. Bir soruyu yanlış yaptıysanız o kısmı okuyun, sonra soruyu yeniden çözün.

1. $R_\theta = \begin{bmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{bmatrix}$: sütunları $\mathbf{e}_1$ ve $\mathbf{e}_2$ vektörlerinin görüntüleridir. $R_\alpha R_\beta$ çarpımının sol üst köşesindeki eleman $\cos\alpha\cos\beta - \sin\alpha\sin\beta = \cos(\alpha + \beta)$, onun altındaki eleman $\sin\alpha\cos\beta + \cos\alpha\sin\beta = \sin(\alpha + \beta)$ olur ve ikinci sütun da aynı yolla bulunur. Demek ki $R_\alpha R_\beta = R_{\alpha + \beta}$. (A1, Kısım 3.1 ve 3.2.)
2. $S\mathbf{u} = 2\mathbf{u}(\mathbf{u}^{\mathsf{T}}\mathbf{u}) - \mathbf{u} = \mathbf{u}$, çünkü $\mathbf{u}^{\mathsf{T}}\mathbf{u} = 1$. $\mathbf{w} = (-4/5, 3/5)$ için $\mathbf{u}^{\mathsf{T}}\mathbf{w} = 0$ olduğundan $S\mathbf{w} = -\mathbf{w}$ bulunur. Demek ki $S$, $\mathbf{u}$ vektöründen geçen doğruya göre yansımadır. $S = \frac{1}{25}\begin{bmatrix} -7 & 24 \\ 24 & 7 \end{bmatrix}$, $S^{\mathsf{T}} S = I$ ve $\det S = (-49 - 576)/625 = -1$. (A1, Kısım 10.6.)
3. $(1, 2, 3) \times (0, 1, 1) = (2 \cdot 1 - 3 \cdot 1, 3 \cdot 0 - 1 \cdot 1, 1 \cdot 1 - 2 \cdot 0) = (-1, -1, 1)$. Bu vektörün iki vektörle iç çarpımları $-1 - 2 + 3 = 0$ ve $-1 + 1 = 0$ olur. (A1, Kısım 1.6.)
4. İlk satır boyunca kofaktörlerle: $1(1 \cdot 0 - 3 \cdot 1) - 2(0 \cdot 0 - 3 \cdot 2) + 1(0 \cdot 1 - 1 \cdot 2) = -3 + 12 - 2 = 7$. (A1, Kısım 7.5.)
5. Karakteristik polinom $(3 - \lambda)^2 - 1$ olup kökleri 4 ve 2'dir. Birim özvektörler, 4 için $(1, 1)/\sqrt{2}$, 2 için $(1, -1)/\sqrt{2}$ vektörleridir ve bunlar ortogonaldir. (A1, Kısım 12.1 ve 12.2.)
6. $\lVert Q\mathbf{x} \rVert^2 = (Q\mathbf{x})^{\mathsf{T}} Q\mathbf{x} = \mathbf{x}^{\mathsf{T}} Q^{\mathsf{T}} Q \mathbf{x} = \mathbf{x}^{\mathsf{T}}\mathbf{x} = \lVert \mathbf{x} \rVert^2$. Ayrıca $1 = \det I = \det(Q^{\mathsf{T}})\det Q = (\det Q)^2$ olduğundan $\det Q = \pm 1$. (A1, Kısım 10.6.)
7. Öteleme matrisi $\begin{bmatrix} 1 & 0 & 2 \\ 0 & 1 & -1 \\ 0 & 0 & 1 \end{bmatrix}$ olur. $(1, 0)$ noktası etrafındaki dönme; önce $(-1, 0)$ kadar öteleme, sonra orijin etrafında dönme, sonra $(1, 0)$ kadar öteleme demektir. Bu yüzden matrisi $\begin{bmatrix} 1 & 0 & 1 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix} \begin{bmatrix} 0 & -1 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix} \begin{bmatrix} 1 & 0 & -1 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix} = \begin{bmatrix} 0 & -1 & 1 \\ 1 & 0 & -1 \\ 0 & 0 & 1 \end{bmatrix}$ olur. Olması gerektiği gibi $(1, 0, 1)$ noktasını sabit bırakır. (A1, Kısım 6.7.)
8. Tam kareye tamamlayın: $q = (x + y)^2 + y^2 - z^2$. $u = x + y$, $v = y$, $w = z$ yeni koordinatlarıyla form $u^2 + v^2 - w^2$ olur. Demek ki imza iki artı ve bir eksi işaretidir, yani $(2, 1)$'dir. Sylvester'ın eylemsizlik yasasına göre $q$'nun başka her köşegen biçimi de aynı işaretlere sahiptir. (A2, Kısım 10.4.)
9. 5 asal olduğu için $\mathbb{Z}/5\mathbb{Z}$ bir cisimdir. $\mathbb{Z}/4\mathbb{Z}$ cisim değildir: $2 \cdot 2 = 0$ olduğundan 2'nin tersi yoktur. $\mathbb{Z}/7\mathbb{Z}$ içinde $3 \cdot 5 = 15 = 1$ olduğundan 3'ün tersi 5'tir. (A2, Kısım 1.1.)
10. $s r s = r^{-1} = r^3$: bir yansıma, dönmenin yönünü tersine çevirir. Yansımalar $s$, $rs$, $r^2 s$ ve $r^3 s$ olmak üzere dört elemandır: ikisi köşegenlere göre, ikisi de karşılıklı kenarların orta noktalarından geçen doğrulara göre yansımadır. (A3, Kısım 1.4.)
11. Her yüz bir dönmeyle başka her yüze götürülebilir, bu yüzden yörüngenin 6 elemanı vardır. O hâlde $|G| = 6 \cdot 4 = 24$. (A3, Kısım 4.2 ve 4.3.)
12. $g(x) = ax + c$ olsun, o zaman $g^{-1}(x) = (x - c)/a$ olur. Buradan $g(g^{-1}(x) + b) = x + ab$ bulunur, bu bir ötelemedir. Demek ki bir ötelemenin her eşleniği bir ötelemedir ve $N$ normaldir. $g(x) = ax$ için $x \mapsto x + b$ dönüşümünün eşleniği $x \mapsto x + ab$ olur. $G$ grubu, $N$ ile $x \mapsto ax$ dönüşümlerinin grubunun yarı direkt çarpımıdır. (A3, Kısım 3.3 ve 7.3.)
13. Evet. Dört dönme, mertebesi 8 olan bir grupta indeksi 2 olan bir alt grup oluşturur. İndeksi 2 olan bir alt grup normaldir, çünkü hem sol yan kümeleri hem sağ yan kümeleri, alt grup ile onun tümleyenidir. (A3, Kısım 3.3.)
14. $ABC$ ve $ACB$ üçgenlerinde $AB$ ve $AC$ kenarları, uzunlukları aynı olan $AC$ ve $AB$ kenarlarıyla eşleşir ve $A$ köşesindeki açı aynı açıdır. KAK ile üçgenler eştir ve $B$, $C$ ile eşleşir. Demek ki $B$ köşesindeki açı $C$ köşesindeki açıya eşittir. (S16, Kısım 2.3.)
15. En büyük açı 7 uzunluğundaki kenarın karşısındadır. $\cos C = (3^2 + 5^2 - 7^2)/(2 \cdot 3 \cdot 5) = -15/30 = -1/2$ olduğundan $C = 120^\circ$. Açılar toplamı $180^\circ$ olduğundan diğer iki açının toplamı $60^\circ$ olur. (S19, Kısım 4.3; S16, Kısım 3.4.)
