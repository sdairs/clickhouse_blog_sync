---
title: "Alexey's favorite features of 2026"
date: "2026-12-27T10:16:42.837Z"
author: "Alexey Milovidov"
category: "Engineering"
excerpt: "Alexey Milovidov looks back at his favorite ClickHouse features of 2026, from faster vector search and JOINs to browser tools, executable UDFs, compiled regex, and Vortex."
---

# Alexey's favorite features of 2026

As 2026 draws to a close, I thought I'd look back at some of my favorite ClickHouse features, just as I did [last year](https://clickhouse.com/blog/alexey-favorite-features-2025). This year also marked [ten years since we made ClickHouse open source](https://clickhouse.com/blog/open-source-10).

<p>The twelve releases from 26.1 to 26.12 contain 474 new-feature PRs &#129411;, 1,808 performance PRs &#8986;, and 5,333 bug-fix PRs &#127812;.</p>

You can read about each release in the posts and presentation below:

[26.1](https://clickhouse.com/blog/clickhouse-release-26-01), [26.2](https://clickhouse.com/blog/clickhouse-release-26-02), [26.3 LTS](https://clickhouse.com/blog/clickhouse-release-26-03), [26.4](https://clickhouse.com/blog/clickhouse-release-26-04), [26.5](https://clickhouse.com/blog/clickhouse-release-26-05), [26.6](https://clickhouse.com/blog/clickhouse-release-26-06), [26.7](https://clickhouse.com/blog/clickhouse-release-26-07), [26.8 LTS](https://clickhouse.com/blog/clickhouse-release-26-08), [26.9](https://clickhouse.com/blog/clickhouse-release-26-09), [26.10](https://clickhouse.com/blog/clickhouse-release-26-10), [26.11](https://clickhouse.com/blog/clickhouse-release-26-11), [26.12 presentation](https://presentations.clickhouse.com/2026-release-26.12/).

## New contributors {#new-contributors}

<style>
.contributors {
  max-height: 250px;
  overflow-y: scroll;
  padding: 1rem;
  border: 1px solid #444;
  border-radius: 4px;
  background: transparent;
  position: relative;
  scrollbar-gutter: stable; /* reserves space for scrollbar */
}

/* Force scrollbar to always be visible */
.contributors::-webkit-scrollbar {
  width: 12px;
  display: block;
}

.contributors::-webkit-scrollbar-track {
  background: #2a2a2a;
  border-radius: 4px;
}

.contributors::-webkit-scrollbar-thumb {
  background: #555;
  border-radius: 4px;
}

.contributors::-webkit-scrollbar-thumb:hover {
  background: #666;
}

.contributors::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  height: 40px;
  background: linear-gradient(to bottom, transparent, #1a1a1a);
  pointer-events: none;
}

.contributors p {
  margin: 0;
  line-height: 1.6;
  color: #ccc;
}
</style>

Thank you to everyone who contributed code, reported bugs, tested releases, or helped other users this year. And a special welcome to everyone who made their first contribution to ClickHouse.

Below are the **649 contributor names** added to [`system.contributors`](https://clickhouse.com/docs/operations/system-tables/contributors) since ClickHouse 25.12:

<div class="contributors">
  <p><em>
/bin/cat, 2919035, 4ertus2, ARON, Aarav, Aaron Harlap, Aaron Knudtson, Aashish Kohli, Aathithya Arasu S, Abdullah Kaya, AbdullahKaya, Abhinav Agarwal, Actuele AI, Adam Albastov, Adegbite Ayoade, Aditya Chopra, Aditya Kumar, Ahaan, Akanshaak, Akhilesh Aji, Alasdair Brown, Aleh Strakachuk, Aleksandr Efimov, Aleksandr Tolkachev, Alex Budkar, Alex Francoeur, Alex Kalmakov, Alex Kuleshov, Alex Parker, Alex Prabhat Bara, Alex Soffronow-Pagonidis, AlexF, Alexander Kuleshov, Alexey Elkin, Alexey Sitnikov, Alexey Smirnov, Ali Ayman, Almaz Kunpeissov, Alsu, AlyHKafoury, Amog Iska, Amogh-Bharadwaj, Amy Chen, Anand Kumar Shaw, Andre Hora, Andre Murbach Maidl, Andrea Debernardi, Andrew Dunn, Andrew Kravchuk, Andrew Slabko, Andrew Wilkins, Andrey Chudnovskiy, Andrey Istratov, Andrey Tarasov, Andrey Tsarevskiy, Andrii Beskomornyi, Andriy Yakovlev, Andy Bradshaw, Angelica Ismailos, AnkitNakhawa, Anton Frost, Anton Kovalenko, Antonio Filipovic, Antonio Álvarez Caballero, Aparajita Pandey, Arbin, Armin Braun, Arsen Muk, Artem Brustovetskii, Artem Kytkin, ArtemovMichael, Aruj Bansal, Arup Chauhan, Arvind Kumar, Ashish Choubey, Ashrith Bandla, Ashwath, Asish Kumar, Asya, Asya Shneerson, Avenir Voronov, Avinash Kamath, Aykhan Shahsuvarov, Azarudeen Shariff A, Azhar Izzannada E, Bala Vignesh S, Bartok, Bartok9, Ben Wu, Benjamin Brown, Bentsi Leviav, Binnn-MX, Blackmorse, Bojan Djurkovic, Brandon Pereira, Brian Deitte, Caio Ishizaka Costa, Callum C, Chester, Chiranmoy Bhattacharya, Chris Lu, Christian Bianchi, Christoph Viebig, Claude, ClickGap, ClickGap AI Bot, ClickGap Bot, Cole Smith, Colton Shepard, CountDocula, Craig Ringer, Cursor Agent, Dan McCombs, Daniel Muino, Daniel Q, Daniel Q. Kim, Daniel Sangorrin, Daria Zhukova, David Dallakyan, David Meng, David Mischke, David Rolfe, David Rozenfeld, Dean Chen, Deepak Divya Tejaswi, Den Kalantaevskii, Denis Voytyuk, Denys Melnyk, Denys Stetsenko, Dergousov Maksim, Desel72, Diego Gomes Tome, Diego Gomes Tomé, Dimitri König, Din, Dmitrii Bezrukov, Dmitrii Tunikov, Dmitriy Borisenko, Dmitry Kovalev, Dmitry Plotnikov, Dmitry Tsybin, Drew Hammond, Dustin Healy, Edouard Oger, Eduardo Gomez Saldias, Eduardo Gómez, Elian Gidoni, Elizabet Oliveira, Emil Sadek, Enric Calabuig, Eric Chen, Eric Kurbanov, Evandro Leopoldino Goncalves, Evandro Leopoldino Gonçalves, Evgeny Kuzin, Fabian Ponce, Farid Adam, Federico Ginosa, Felix Bernhard, Finn, Fisnik Kastrati, Flavio Malavazi, Foad Lotfifar, Francisco Garcia Florez, Frank Denis, François Martin, Friedrich ten Hagen, Fábio Neves, GON, Gagan Dhakrey, GalBenMoshe, Garen J. Torikian, Gaurav Dubey, George MacRorie, George Viamontes, Gerald Latkovic, GertL, Gheorghe Pucea, Gleb Popov, Goutam Adwant, Groene AI, Gülçin Yıldırım Jelinek, Hafiar, Hamid, Hamza Wasim, Hank Cui, Hank Hoffmeier, Hanzi Jiang, Haowen Feng (from Dev Box), Harikrishnan Prabakaran, Hasyimi Bahrudin, Hechem Selmi, Henry Su, Herman Schaaf, Héctor Pablos, Ian Rakhmatullin, Ilia Demianenko, Ilias, Ilias Aberkane, Ilya Perstenev, Itamar Tempelhof, Ivan Gorin, Ivan Mantova, Ivan N. Taranov, Ivan Shelestov, Ivan Tkachev, Ivan Tkatchev, JIaQi, JIaQi Tang, Jaap Elst, Jack Danger, Jack Knudson, JackFielding, James Cunningham, James Sanders, JasonLi-cn, Javier G. Sogo, Jay Pokale, Jaysurya Ray, JingYanchao, Jitendra, Jithin Zachariah, Joe Redfern, Joe Smith, Joel Bandi, Joey Yu, John Tanzer, Johnny Metz, Jonathan Ackerman, Jonathan Albrecht, Jordan Bertasso, Jords, Jose Muñoz, Josh Carp, Joshua, Juan Ruiz Gomez, Juanjo, Julia Vallina, Julio Jordan, K, KD2YCU, Kaili Gu, Karissa Van Baulen, Karun, Karun Anantharaman, Kc Balusu, Keguang Xu, Kelly Toole, Kelsey Schlarman, Ken Hu, Kermit, Kevin Biju, Kien Nguyen Tuan, Kirill Kopienko, Kirill Shcherbatov, Kirill Shokhin, Knut-Aage-Hofseth, Konstantin Plis, Kristóf Szerencsi, Krithika Balagurunathan, Kseniia, Lalit Yadav, Larry Snizek, Lavkush Kumar, Lazizbek Ergashev, Le Zhang, LeeTeng2001, Lefteris Gilmaz, Luc Leray, Lucas, Luis Neves, Luke, Luís Lizardo, LyJacky, MakerYuichi, Maksim Andreev, Maksim Dergousov, Maksim Kozlov, Maksim Moisiuk, Manuel Cadarso, Maoyao233, Marat Dulin, Marcos Panichella, Mark Dawson, Marouane-elfadli, Matheus Agio Nerone, Matheus Nerone, Mathuranath Metivier, Matt Klein, Michael Jarrett, Michael Russell, Mihai Zegheru, Mihir G, Mike Heffner, Mike Lewis, Mike Shi, Mikhail Kot, Minh Vu, Mishalski, Mishel Veksler, Mohamed Abdelhalim, Mohamed Hussain, Mohammed Sohail, Mohd Irshad, Mostafa Mohamed Salah, Muhammad Soliman, MukundaKatta, MunMunMiao, Murphy, MyeongjunKim, NIKTONIKTO717, Navneet Kumar, Nazarii Piontko, NeedmeFordev, Neeraj Upadhyay, Nick Akey, Nikita Semenov, Nikolai Ovchinnikov, Nishant, Nishant Agarwal, Nuno Adrego, Oleg Kruglov, Oleg Milanov, Omar Eladawy, Onyx2406, Oranje AI, Pablo Francisco Pérez Hidalgo, Padraic Slattery, Patrick Pichler, Paul Annesley, Pavel Kravtsov, Peng, Perfloop Agent, Philip Li, Piotr Kubaj, Pratham Nayak, Pratheesh, Praveen Kumar, Prince Maurya, Pulk17, RJ, RagamuffinCat, Rahul, Rahul Malik, Rahul Nair, Ramarajusairajesh, RamiDarwiche, Raphaël, Raquel Barbadillo, Ravi Kumar L, Ray Winkelman, Raymond Lee, Refael, RenzoMXD, Ria Khatoniar, Ria-K912, RiaK912, Ricardo Muhlstedt, Rion Bora, Riyane El Qoqui, Rohith Pariki, RohithPariki, Rory Shanks, Roy Sindre Norangshol, Ryan Cunningham, S Bala Vignesh, SBALAVIGNESH123, SKULLFIRE07, Saad Khan, Saarthak Gupta, Sacheendra Talluri, Sam Wolfberg, SamWolfberg, Samuel Krempaský, Sankalp Thakur, Sayantanu Dey, Schum, Sean Reid, Sebastian Vercruyssse, Semen Checherinda, Serafym Honcharov, Sergey Chernov, Sergey Kuznetsov, Sergey Veletskiy, Serhiy Bzhezytskyy, Shadow88Mornach, Shahzeb Ali, Shajahan Palayil, Shashwat Pratap, Shawn Chen, Sridhar Muruganandham, Stack Slayer AI, Stanislav, Steve Lerner, Steven Stone, Sven Eliasson, Taeknology, Takayuki Enomoto, Takumi Hara, Tamish Mhatre, Thien Phan, Thomas Cabral, Thomas Sileghem, Timothy Kurniawan, Tod Trevillian, Tom Alard, Tyagiquamar, UberDever, Ugo Sangiorgi, Umang Agrawal, Unamed, Utkal Singh, Uwez Khan, Vadim Ilves, Vadim Lopatin, Valerii Mordovskii, Valerii Petrov, Valery Petrov, Varoon Pazhyanur, Vasily Chekalkin, Vector, Venkata  Vineel, Venkata Vineel, Victor Zhou, VighneshPath, Vikash, Vinayak Joshi, Vincent Voyer, Visakh Unnikrishnan, Vismay, Vitaly Pryakhin, Vlad, Vladimir Chemeris, VrtxOmega, Walt Ribeiro, Wegz, Wenyu Chen, William Hatcher, XanderYoon, XiaoBinMu, Xuewei Wang, Yan Alexandre, Yang Hu, Yanjun Qiu, Yaroslav Briukhovetskyi, Yash, Ye Yuan, Yechezkel Rabinovich, Yecine Megdiche, Yiyang Shao, Yongqiang Tian, Young, YoungjuKim, Youssef Kadry, Yue, Yue Ni, Yuri Fedoseev, Zach Rippas, ZachEddy, ZainnQureshii, Zeynel Koca, a.akhondi, abdelhalim, abduldjafar, addshore, adityaksolves, ajay tomar, alexbakharew, alexprabhat99, alwaysprince05, amirreza1307, amogiska, anand-tradesea, andyzzhao, anton.yakushev, antonioscaramuzzino, aparajita, aq1u, arc1999, artemkulyk, ashishch432, ashrithb, asyablue22, avinash, awss, azharizz, bakhtiiartashbolotov, bentsileviav, bernardlim, bhive9, bisht2050, bunjj, cadarso77, ch-samuel-reviewer-1, clickgapai, clickhouse-cloud-ci[bot], clickhouse-docs-bot, clickhouse-gh[bot], clickhouse-robot-gh, coderashed, comino, cuishuang, danbugs, daun-gatal, daxzel, deusgaudio, dhruvtaneja-ch, dimbo4ka, dk-github, dosedaf, duongynhi000005-oss, dwagner-decix, egor romanov, erezrokah, euvre, fabiovincenzi, fidelaggio, franchb, francisconeves-clickhouse, functioncrafter, gaurav0107, gayanMatch, gelsonbagetti, ggmolly, gonappuccino, groeneai, gudauu, harikrishnan94, heitzlki, ibrahim karimeddin, jacky, jaehanbyun, jayvenn21, jitendra, jithinzac, jordiori, kaguya sama, kalyanamdewri, kasimtj, key-arg, kgeg401, kolsha, kyungryun, lazerg, lefteris gilmaz, leonard9893, lijingxuan92, linhaojie, linjiayu, linjiayu1025-collab, linsen, lioshik, liuguangliang, locadex-agent[bot], lureilly1, lzp, maederm, malgamves, manerone, mariahlynnenagy, martinfrancois, matanper, mcalfin, miao tang, mikakot, mintlify[bot], mohaidoss, mohammedImad10, mosya415, motsc, mu-soliman, murphy-4o, mzitnik, namtran1812, nerve-bot, ngagejason, noob, ofeliacode, paf91, pavol kutaj, perst20, peter15914, phulv94, pranavt84, pratyush-anand1444, quantrail-admin, rksrinivasan-striim, rohity, sakshichitnis27, sayondeep, serprex, seva-potapov, shubhamojha1, simonhammes, singhpratech, siwakorn.r, slach, sleepingeight, sourcelliu, speeedmaster, spider-yamet, starpact, statxc, sugaf1204, sunliqiang, sunyeongchoi, superdiaodiao, syoshida20, t, tanner-bruce, tars, thewisenerd, tianhui-fu, tridao, trusty-tiger, turbolytics, turbolytics.io, uber, ultrabig, unintended, uwezkhan, vahid, vahid sohrabloo, valerypetrov, vanchaklar, vector524, vevan05, vismaytiwari, vyalamar, wandersofb, wangchenguang, wangshun, wangzhibo, withlin, xiaobin, xnervwang, xuir268, yisamlee, yiyang-shao, ymy, yousefQadry, zainulabidin302, zhanglangning, zhangzhibiao, zhao-xiaogang, zhiqiang-hhhh, zxuhan7, Álvaro Niño, Éco
  </em></p>
</div>

And now for my favorite features of the year.

## Faster vector search with QBit {#vector-search-at-scale}

Last year, I wrote about [QBit](https://clickhouse.com/blog/qbit-vector-search), introduced by Raufs Dunamalijevs in ClickHouse 25.10. It stores vector embeddings as independently readable bit planes, so each query can choose how many bits to read. QBit became production-ready in [26.2](https://clickhouse.com/blog/clickhouse-release-26-02#production-ready-text-index-and-qbit-data-type), and in 26.7 we added Int8 quantization, strided storage, and randomized Hadamard rotations.

These improvements matter when searching large collections of embeddings. QBit still scans every candidate vector, but we can reduce how much data it reads for each one. With `QBit(Int8, N)`, embeddings are quantized to an eight-bit representation, and each query can read anything from one to all eight bit planes.

We can now choose how many dimensions to read as well. For example, an embedding column, `emb`, can have the following type:

<pre><code type='click-ui' language='sql'>
emb QBit(Int8, 1024, 256)
</code></pre>

The optional third parameter is the **stride**: the number of dimensions stored together in each independently readable group. The total dimension count must be divisible by the stride. Here, `1024 / 256 = 4`, so we get four groups, each with eight bit planes, giving us 32 (`4 × 8`) streams on disk.

When the stride is smaller than the total dimension count, it must also be a multiple of eight. If omitted, it defaults to the full dimension count, putting all dimensions in one group.

Given an `images` table with this column and a query vector `target`, we can search using just four bits from the first 256 dimensions:

<pre><code type='click-ui' language='sql'>
SELECT id
FROM images
ORDER BY cosineDistanceTransposedQuantized(
    emb,
    target,
    4,     -- read four bit planes
    256    -- read the first 256 dimensions
)
LIMIT 10;
</code></pre>

Only the four green streams in the diagram below need to be read:

![QBit strided storage: a query reads four bit planes from the first 256 dimensions and skips the remaining streams.](https://clickhouse.com/uploads/qbit_strided_storage_dark_2abf8de18b.png)

That's one eighth of the Int8 vector payload, or about 3% of the equivalent Float32 payload, before compression. Reading fewer bits and dimensions trades some recall for less I/O and less work calculating distances. Shorter prefixes are particularly useful with embeddings trained using [Matryoshka Representation Learning](https://arxiv.org/abs/2205.13147), where those prefixes are designed to remain useful representations.

We also added the `randomHadamardTransform` function to improve the quality of quantization. Applying the same rotation to the stored vectors and the query vector preserves their distances while spreading information more evenly across dimensions. This can reduce the information lost when the values are quantized.

You can explore these trade-offs in [embeddings.info](https://embeddings.info/), an image-embedding explorer I built on ClickHouse. Select an image, find similar images, then change the representation, rotation, bit precision, or number of dimensions and see how the results and query time change:

![Embeddings Explorer showing a colourful embedding map, similar cat images, and controls for representation, rotation, bits, and dimensions.](https://clickhouse.com/uploads/623612659_58de543d_aa71_41f5_872a_5d8202c5e420_400b7737c7.png)

The [26.7 release post](https://clickhouse.com/blog/clickhouse-release-26-07#faster-vector-search-with-qbit) explains the individual improvements, and the explorer's implementation and data pipelines are available in the [ClickHouse/embeddings repository](https://github.com/ClickHouse/embeddings).

## The adaptive aggregator {#adaptive-aggregator}

The adaptive aggregator has been a long time coming. We've been working towards an algorithm that combines the strengths of merging and splitting aggregation since 2016. This year, thanks to the work of Nihal Z. Miaji, it arrived in [ClickHouse 26.8](https://clickhouse.com/blog/clickhouse-release-26-08#group_by_performance_improvements).

With merging aggregation, each thread builds its own hash table, and the results are merged at the end. This works well when many rows share the same keys, but with millions of distinct keys, each thread can build a large hash table containing many of the same keys as the other threads.

Splitting aggregation sends rows with the same key to the same thread, avoiding that duplication. But if a few keys account for most of the rows, some threads end up doing much more work than others.

The adaptive aggregator combines these approaches. Each thread starts by aggregating into its own hash table. Once that table reaches a size threshold, it continues updating existing keys but sets aside rows with new keys for the final aggregation. This keeps the benefits of local aggregation without letting every thread's hash table keep growing.

Nihal made this process faster and more memory-efficient in [26.11](https://clickhouse.com/blog/clickhouse-release-26-11#faster-adaptive-aggregator). The release post demonstrates it on a database containing 100 million generated page views from about 20 million visitors. We can find the visitors with the most page views using the following query:

<pre><code type='click-ui' language='sql'>
SELECT visitor_id, count() AS views
FROM page_views
GROUP BY visitor_id
ORDER BY views DESC
LIMIT 10;
</code></pre>

In that example, with 24 threads, the query took around 0.9 seconds with the adaptive aggregator disabled and 0.24 seconds with it enabled. Peak memory fell from about 6 GiB to 667 MiB. That's roughly 3.8 times faster, using about one ninth of the memory.

The adaptive aggregator is enabled by default, so existing `GROUP BY` queries can benefit without any SQL changes. You can find the dataset setup and full results in the [26.11 release post](https://clickhouse.com/blog/clickhouse-release-26-11#faster-adaptive-aggregator).

## JOINs that skip work and choose better plans {#join-improvements}

Back in [May 2024](https://presentations.clickhouse.com/2024-release-24.5/), I said that you would see JOIN improvements in every ClickHouse release. In 2026, that work continued with the ability to use JOIN keys to skip data before reading it, and a new default algorithm for choosing join orders.

ClickHouse can now check JOIN keys from the right-hand table against the left-hand table's indexes and skip reading data that cannot contain a match. Shankar Iyer added this long-awaited optimization in 26.7.

For example, this query on the [TPC-H dataset](https://clickhouse.com/docs/getting-started/example-datasets/tpch) calculates revenue from line items belonging to orders with a total price above 500,000:

<pre><code type='click-ui' language='sql'>
SELECT
    sum(l.l_extendedprice * (1 - l.l_discount)) AS revenue
FROM lineitem AS l
INNER JOIN orders AS o ON l.l_orderkey = o.o_orderkey
WHERE o.o_totalprice > 500000;
</code></pre>

ClickHouse first filters `orders` and builds hash tables from the surviving rows. It also builds a compact runtime filter from their order keys. Before 26.7, this filter could reject non-matching `lineitem` rows before the more expensive hash-table lookup, but those rows still had to be read:

![Before 26.7: order keys form a runtime filter that rejects lineitem rows after reading them, before hash-table lookups.](https://clickhouse.com/uploads/Blog_release_26_07_003_1836daafcc.png)

In 26.7, the collected keys can also be used during primary-key and skip-index analysis on `lineitem`. When the indexes show that a granule cannot contain matching rows, ClickHouse skips it entirely. A granule is a group of rows processed together, usually 8,192 rows. The new step is highlighted in the diagram below:

![From 26.7: keys from the runtime filter also guide index analysis, allowing entire lineitem granules to be skipped before reading.](https://clickhouse.com/uploads/Blog_release_26_07_004_251892a7c4.png)

The [26.7 release post](https://clickhouse.com/blog/clickhouse-release-26-07#the-right-side-of-a-join-can-now-prune-the-left) benchmarks this query on TPC-H at scale factor 100, using an AWS `m6i.8xlarge` instance with 32 vCPUs and 128 GiB of RAM. It switches runtime filtering, runtime-filter index analysis, and streaming skip-index evaluation off and on together. With the query condition cache disabled in both cases, the fastest of three runs gave:

| Optimization settings | Query time | Rows processed | Data processed |
|-----------------------|------------|----------------|----------------|
| All three disabled | 0.597 seconds | 750.04 million | 13.23 GB |
| All three enabled | 0.097 seconds | 162.98 million | 1.41 GB |

Together, these optimizations made the query about 6.2 times faster.

The other improvement builds on the join reordering I covered last year. ClickHouse already had a cost-based JOIN optimizer. In 26.7, Fisnik Kastrati added DPsub as a new search algorithm for it, alongside the existing greedy and DPsize algorithms. DPsub explores alternative join orders and uses the optimizer's cost model to select the plan with the lowest estimated cost. For example, applying a selective join early can leave far fewer rows for subsequent joins to process. In [26.11, the optimizer began using DPsub by default](https://clickhouse.com/blog/clickhouse-release-26-11#new-default-join-optimizer), with the greedy algorithm as a fallback for larger join graphs.

The optimizer can also reorder `LEFT`, `RIGHT`, and `FULL` outer joins, as well as `SEMI` and `ANTI` joins. These require care: changing their order can change which rows appear in the result. A conflict detector restricts the search to reorderings that preserve the result. Fisnik's [optimizer deep dive](https://clickhouse.com/blog/the-new-cost-based-join-optimizer-with-reordering-support-for-non-inner-joins) explains how this works, with examples of the plans it finds.

## The built-in browser tools {#built-in-browser-tools}

ClickHouse's built-in browser tools received a lot of attention this year. In [26.7](https://clickhouse.com/blog/clickhouse-release-26-07#the-built-in-web-ui-grows-into-a-real-sql-workspace), the `/play` interface gained persistent query tabs, schema-aware autocompletion, a better database browser, and more ways to explore results. You can pin a column while scrolling a wide table, or use color to see patterns in the values. Later, notebook mode added query and Markdown cells, so an analysis and its explanation can live together.

In ClickHouse 26.9 Luis Neves added [an experimental embedded SQL Console](https://github.com/ClickHouse/ClickHouse/pull/100406) at `/ui`, giving us another way to run queries. This is a standalone build of the console available in ClickHouse Cloud, served directly by the ClickHouse server. It sits alongside `/play` and the browser-based client at `/webterminal`.

The console's chart builder lets us choose a chart type, assign columns to the axes, and split results into multiple series. We can save queries and return to them from the sidebar, or browse tables to preview their data, inspect columns, and read their `CREATE TABLE` statements.

In the video below, Mark uses the SQL console to turn property sales results into a line chart with one series per property type, before going on to save the query and explore the table schema:

<iframe width="768" height="432" src="https://www.youtube.com/embed/xubbrIx2y5w?start=181" title="ClickHouse SQL Console: charts, saved queries, and schema exploration" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

Understanding a database also means understanding how its objects depend on each other. Nikita Mikhaylov made this easier by adding the [Schema Visualizer](https://github.com/ClickHouse/ClickHouse/pull/105276) in 26.6, available at `/schema`. It draws the dependencies between tables, views, materialized views, dictionaries, and Distributed tables.

This becomes particularly useful when materialized views form a chain. We can follow a source table through successive aggregations, click an object to inspect its columns and `CREATE` statement, and hide object types to focus on the part of the schema we are interested in.

In the following demo, Mark starts with a sales table and adds incremental and cascading materialized views, a refreshable materialized view, a dictionary, and a Distributed table. The diagram grows as each object is created:

<iframe width="768" height="432" src="https://www.youtube.com/embed/GJx3O87NXRY" title="ClickHouse Schema Visualizer: building and exploring a database dependency graph" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

The server also provides searchable reference documentation at `/docs`, matching the ClickHouse version you are running. Mark's [embedded documentation demo](https://www.youtube.com/watch?v=IW-JLKv4WPI) shows how to look up functions, settings, and other reference material without leaving the server.

## Making executable UDFs easier to use {#executable-udfs}

ClickHouse has supported [executable user-defined functions](https://clickhouse.com/docs/reference/functions/regular-functions/udf#executable-user-defined-functions) for several years. They let us call external programs from SQL, but creating one was a bit cumbersome: we had to prepare the executable and write a separate configuration file describing how ClickHouse should run it.

In 26.7, Daniil Timižev and I added experimental **server-side drivers for executable UDFs**. Each driver defines how to process source code for a particular language or toolchain and produce the executable and configuration that ClickHouse needs. Once an administrator has configured a driver, users can define functions through `CREATE FUNCTION`, including the source code in the statement.

The feature remains experimental in 26.11 and is disabled by default. For example, the implementation includes a proof-of-concept `GVisorC` driver for C functions. Before using it, an administrator must enable the server setting `allow_experimental_executable_udf_drivers`, configure the driver, and install its required build tools and gVisor runtime. The example drivers are supplied in the source tree and are not installed by ClickHouse packages.

With that setup in place, we can define a function like this:

<pre><code type='click-ui' language='sql'>
CREATE FUNCTION add_in_c
ARGUMENTS (x UInt8, y UInt8)
RETURNS Int64
ENGINE = GVisorC()
AS 'return (int64_t) x + (int64_t) y;';
</code></pre>

`ENGINE = GVisorC()` selects the configured driver, and the `AS` clause contains a C function body. The driver wraps that body in a program, compiles it, and generates the executable-UDF configuration. ClickHouse then loads the function through its existing executable-UDF machinery; this driver runs the generated executable inside a [gVisor](https://gvisor.dev/) sandbox.

We can then call the function just like we'd call any other function:

```sql
SELECT add_in_c(40, 2);
```

```text
┌─add_in_c(40, 2)─┐
│              42 │
└─────────────────┘
```

The function definition is persisted and will therefore survive server restarts. Dropping it invokes the driver's cleanup command, if one is configured.

The provided example drivers, `GVisorC`, `DockerC`, and `UnsafeC`, all support C, using different execution environments. The driver mechanism is language-independent, so Python, Rust, and other languages can be supported by adding a suitable driver and its runtime or toolchain. Ready-made drivers for those languages are not currently included.

The [26.7 release post](https://clickhouse.com/blog/clickhouse-release-26-07#drivers-for-executable-udfs) explains the creation process and links to the example driver configuration and scripts.

## Compiling regular expressions into native code {#compiled-regular-expressions}

ClickHouse already uses [RE2](https://github.com/google/re2) for regular expressions and [Vectorscan](https://github.com/VectorCamp/vectorscan) to accelerate suitable patterns with SIMD instructions. In 26.7, I added another way to make these queries faster: a just-in-time compiler for regular expressions.

For supported patterns, ClickHouse uses LLVM to generate native machine code specialized for the expression and optimized for the CPU running the query. This can accelerate `match`, `extract`, `extractAll`, `replaceRegexpOne`, `replaceRegexpAll`, and eligible `LIKE` expressions.

The [26.7 release presentation](https://presentations.clickhouse.com/2026-release-26.7/) demonstrates this with 20 million generated strings, such as `user42@example42.com`. The query checks each string against a pattern containing character classes, repetitions, and a literal domain suffix:

<pre><code type='click-ui' language='sql'>
SELECT count()
FROM
(
    SELECT concat(
        'user', toString(number),
        '@example', toString(number % 100), '.com'
    ) AS s
    FROM numbers(20000000)
)
WHERE match(s, '^[a-z]+[0-9]+@example[0-9]+\\.com$');
</code></pre>

In the published results, the query ran roughly 2.5 times faster in 26.7:

| Version | Query time |
|---------|------------|
| 26.6 | 2.7 seconds |
| 26.7 | 1.1 seconds |

The `compile_regular_expressions` setting is enabled by default, allowing ClickHouse to compile supported patterns. If a pattern cannot be compiled, ClickHouse automatically uses RE2 to evaluate it, even with the setting enabled. Existing queries can benefit without changing their SQL or disabling compilation for unsupported patterns. You can read more in the [26.7 release post](https://clickhouse.com/blog/clickhouse-release-26-07#regular-expressions-compiled-to-native-code).

## Reading and writing Vortex {#vortex}

Vortex was my top feature in the 26.11 release. It's an [open-source columnar file format](https://vortex.dev/) designed for fast scans, random access, and compression. Maksim Dergousov and I worked on [adding support for reading and writing it in ClickHouse](https://clickhouse.com/blog/clickhouse-release-26-11#reading-and-writing-vortex-files).

You can query an existing Vortex file directly with SQL, without first importing it into a table, and write the results to another Vortex file. ClickHouse infers the input schema, so we don't need to define the columns ourselves.

Mark demonstrates this with [FineWeb](https://huggingface.co/datasets/HuggingFaceFW/fineweb), Hugging Face's collection of cleaned and deduplicated web text for training language models. A [Vortex conversion](https://huggingface.co/datasets/vortex-data/fineweb) is available on Hugging Face. The demo uses one shard containing just over a million web pages, with their text, URLs, crawl metadata, and token counts.

<iframe width="768" height="432" src="https://www.youtube.com/embed/BsmTK-pa5ks" title="Reading and writing Vortex files with ClickHouse" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

With the shard downloaded to `data/fineweb.vortex`, we can use ClickHouse Local to inspect its schema:

<pre><code type='click-ui' language='sql'>
DESCRIBE file('data/fineweb.vortex', Vortex);
</code></pre>

If we want to create another Vortex file containing only English Wikipedia pages, we could do that with the following query:

<pre><code type='click-ui' language='sql'>
SELECT *
FROM file('data/fineweb.vortex', Vortex)
WHERE domain(url) = 'en.wikipedia.org'
INTO OUTFILE 'output/wikipedia.vortex';
</code></pre>

ClickHouse infers the output format from the `.vortex` extension. We could also specify `FORMAT Vortex` explicitly. The resulting file can be queried in exactly the same way:

<pre><code type='click-ui' language='sql'>
SELECT
    count() AS pages,
    sum(token_count) AS tokens
FROM file('output/wikipedia.vortex', Vortex);
</code></pre>

For the shard used in the demo, the exported file contains 1,170 pages and 2,680,162 tokens, matching the filtered source data. The [26.11 release post](https://clickhouse.com/blog/clickhouse-release-26-11#reading-and-writing-vortex-files) includes the download command and the full example.

## An AI agent in the client {#ai-agent-in-the-client}

For my last feature, we return to the command line. In 26.12, I added an AI agent to `clickhouse-client` and `clickhouse-local`. It can explore the database schema, look up documentation, run queries, and more.

You can type `?` at the prompt to enter agent mode. In the Christmas release demo, we used a database called `santa`, with tables for children, gifts, and reindeer. We asked:

```text
? which 5 countries in the santa database have the most nice children?
```

The agent listed the tables, inspected the definition of `children`, and ran a query to count the children marked as nice in each country. It can discover the table and column names itself, so we don't need to copy/paste the schema.

The agent also sees our recent queries, their results, and their errors. If a query fails, we can type `? fix` to ask it to investigate. In the demo, our query used `nmae` instead of `name`. The agent fixed the column name before running the query again. You can see both workflows in the [26.12 release demo](https://presentations.clickhouse.com/2026-release-26.12/?full#61).

You can type `? login` to choose a provider. The client supports Anthropic, OpenAI, Gemini, Amazon Bedrock, and local models through Ollama or LM Studio. If `aiGenerate` is already configured on the server, the agent can use it without additional setup in the client. The selected provider receives the question, recent query context, and the schema information the agent looks up.

Read-only queries will run automatically, but other operations require confirmation. 

## Conclusion {#conclusion}

Some of my favorite improvements are the ones you get simply by upgrading. The adaptive aggregator, compiled regular expressions, and better JOIN plans can improve existing queries without changing their SQL. I want these optimizations to work well by default, without fine-tuning and extra settings.

Thank you to everyone who contributed this year. Try these features on your own data, and tell us what we should improve next.