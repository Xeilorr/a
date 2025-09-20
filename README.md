<!DOCTYPE html>
<!-- saved from url=(0064)file:///C:/Users/Allen%20Guillermo/Downloads/EinsteinValdez.html -->
<html lang="en"><head><meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
    
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Delicious in Dungeon</title>
    <link href="./DungeonMeshi 2_files/css2" rel="stylesheet">
    <style>
        body {
            font-family: 'Poppins', sans-serif;
            background: linear-gradient(to bottom, #eaf6fd, #f4f4f4);
            color: #333;
            line-height: 1.6;
            margin: 0;
            padding: 0;
            text-align: center;
            overflow-x: hidden;
        }

        header {
            background: linear-gradient(to right, #2980b9, #6dd5ed);
            color: white;
            padding: 20px 0;
        }

        h1 {
            font-family: 'Bebas Neue', cursive;
            font-size: 3em;
            margin: 0;
        }

        nav {
            margin: 20px 0;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 0 15px;
            font-size: 1.2em;
            transition: transform 0.3s, color 0.3s;
        }

        nav a:hover {
            transform: scale(1.1);
            color: #e74c3c;
        }

        main {
            padding: 20px;
        }

        .parallax {
            background-image: url('https://www.uk-anime.net/images/articles-did-inner.jpg');
            height: 400px;
            background-attachment: fixed;
            background-position: center;
            background-repeat: no-repeat;
            background-size: cover;
            position: relative;
            z-index: -1;
        }

        section {
            margin: 40px 0;
            padding: 20px;
            background-color: white;
            border-radius: 10px;
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.2);
            position: relative;
            z-index: 1;
            animation: fadeIn 1s ease-in;
        }

        h2 {
            font-family: 'Bebas Neue', cursive;
            color: #2980b9;
            font-size: 2.5em;
            margin-bottom: 10px;
        }

        .character-list {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 20px;
        }

        .character {
            background-color: #ecf0f1;
            border-radius: 10px;
            padding: 15px;
            width: 200px;
            transition: transform 0.3s, box-shadow 0.3s;
            text-align: center; /* Center text */
        }

        .character:hover {
            transform: scale(1.05);
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.2);
        }

        .character img {
            max-width: 100%;
            border-radius: 8px;
        }

        .chapter-list {
            margin-top: 20px;
            text-align: left;
        }

        .chapter-list a {
            display: block;
            padding: 10px;
            background-color: #eaeaea;
            border-radius: 5px;
            margin: 5px 0;
            transition: background-color 0.3s, transform 0.3s;
            position: relative;
        }

        .chapter-list a:hover {
            background-color: #d5d5d5;
            transform: scale(1.05);
        }

        footer {
            background-color: #2980b9;
            color: white;
            padding: 10px 0;
            position: relative;
            bottom: 0;
            width: 100%;
        }

        @keyframes fadeIn {
            from {
                opacity: 0;
            }

            to {
                opacity: 1;
            }
        }

        @media (max-width: 768px) {
            .character-list {
                flex-direction: column;
                align-items: center;
            }
        }
    </style>
</head>

<body>
    <header>
        <h1>Delicious in Dungeon</h1>
        <nav>
            <a href="file:///C:/Users/Allen%20Guillermo/Downloads/EinsteinValdez.html#characters">Characters</a>
            <a href="file:///C:/Users/Allen%20Guillermo/Downloads/EinsteinValdez.html#chapters">Chapters</a>
            <a href="file:///C:/Users/Allen%20Guillermo/Downloads/EinsteinValdez.html#about">About</a>
        </nav>
    </header>

    <div class="parallax"></div>

    <main>
        <section id="characters">
            <h2>Main Characters</h2>
            <div class="character-list">
                <div class="character">
                    <b>Laios</b>
                    <img src="./DungeonMeshi 2_files/Transparent_Laios_Touden.png" alt="Laios">
                    <p>The main protagonist and leader of the group, known for his adventurous spirit.</p>
                </div>
                <div class="character">
                    <b>Chilchuck</b>
                    <img src="./DungeonMeshi 2_files/Chilchuck_Transparent.png" alt="Chilchuck">
                    <p>A skilled thief who provides comic relief and clever solutions.</p>
                </div>
                <div class="character">
                    <b>Falin</b>
                    <img src="./DungeonMeshi 2_files/Falin_trans.png" alt="Falin">
                    <p>A mage with a deep knowledge of magic and the dungeon's secrets.</p>
                </div>
                <div class="character">
                    <b>Marcille</b>
                    <img src="./DungeonMeshi 2_files/Marcille_Transparent.png" alt="Marcille">
                    <p>A warrior with a strong sense of justice and a love for cooking.</p>
                </div>
                <div class="character">
                    <b>Senshi</b>
                    <img src="./DungeonMeshi 2_files/Transparent_Senshi.png" alt="Senshi">
                    <p>A stocky dwarf skilled at navigating the dungeon and cooking delicious meals.</p>
                </div>
            </div>
        </section>

        <section id="chapters">
            <h2>All Chapters</h2>
            <div class="chapter-list" id="chapter-list">
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_1">Chapter 1</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_2">Chapter 2</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_3">Chapter 3</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_4">Chapter 4</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_5">Chapter 5</a>
                <span id="see-more" style="cursor: pointer; color: blue; text-decoration: underline;">See More</span>
            </div>
            <div class="hidden-chapters" style="display: none;">
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_6">Chapter 6</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_7">Chapter 7</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_8">Chapter 8</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_9">Chapter 9</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_10">Chapter 10</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_11">Chapter 11</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_12">Chapter 12</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_13">Chapter 13</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_14">Chapter 14</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_15">Chapter 15</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_16">Chapter 16</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_17">Chapter 17</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_18">Chapter 18</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_19">Chapter 19</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_20">Chapter 20</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_21">Chapter 21</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_22">Chapter 22</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_23">Chapter 23</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_24">Chapter 24</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_25">Chapter 25</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_26">Chapter 26</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_27">Chapter 27</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_28">Chapter 28</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_29">Chapter 29</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_30">Chapter 30</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_31">Chapter 31</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_32">Chapter 32</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_33">Chapter 33</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_34">Chapter 34</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_35">Chapter 35</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_36">Chapter 36</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_37">Chapter 37</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_38">Chapter 38</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_39">Chapter 39</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_40">Chapter 40</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_41">Chapter 41</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_42">Chapter 42</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_43">Chapter 43</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_44">Chapter 44</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_45">Chapter 45</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_46">Chapter 46</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_47">Chapter 47</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_48">Chapter 48</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_49">Chapter 49</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_50">Chapter 50</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_51">Chapter 51</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_52">Chapter 52</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_53">Chapter 53</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_54">Chapter 54</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_55">Chapter 55</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_56">Chapter 56</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_57">Chapter 57</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_58">Chapter 58</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_59">Chapter 59</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_60">Chapter 60</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_61">Chapter 61</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_62">Chapter 62</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_63">Chapter 63</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_64">Chapter 64</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_65">Chapter 65</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_66">Chapter 66</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_67">Chapter 67</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_68">Chapter 68</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_69">Chapter 69</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_70">Chapter 70</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_71">Chapter 71</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_72">Chapter 72</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_73">Chapter 73</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_74">Chapter 74</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_75">Chapter 75</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_76">Chapter 76</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_77">Chapter 77</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_78">Chapter 78</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_79">Chapter 79</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_80">Chapter 80</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_81">Chapter 81</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_82">Chapter 82</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_83">Chapter 83</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_84">Chapter 84</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_85">Chapter 85</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_86">Chapter 86</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_87">Chapter 87</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_88">Chapter 88</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_89">Chapter 89</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_90">Chapter 90</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_91">Chapter 91</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_92">Chapter 92</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_93">Chapter 93</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_94">Chapter 94</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_95">Chapter 95</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_96">Chapter 96</a>
                <a href="https://delicious-in-dungeon.fandom.com/wiki/Chapter_97">Chapter 97</a>
            </div>
        </section>

        <section id="about">
            <h2>About the Series</h2>
            <p><b>Delicious in Dungeon</b> (Dungeon Meshi) is a Japanese <a href="https://en.wikipedia.org/wiki/Manga">manga</a> series written and illustrated by <a href="https://en.wikipedia.org/wiki/Ryoko_Kui">Ryoko Kui</a>. The story follows a group of adventurers who venture into a dungeon to rescue one of their own, all while facing various monsters and challenges. What sets this series apart is its unique focus on cooking and food, as the characters often prepare and eat the monsters they encounter.</p>
        </section>
    </main>

    <footer>
        <p>© 2025 Delicious in Dungeon. All rights reserved. Created by x</p>
    </footer>

    <script>
        document.getElementById('see-more').onclick = function() {
            var hiddenChapters = document.querySelector('.hidden-chapters');
            if (hiddenChapters.style.display === 'none') {
                hiddenChapters.style.display = 'block';
                this.innerText = 'See Less';
            } else {
                hiddenChapters.style.display = 'none';
                this.innerText = 'See More';
            }
        };
    </script>


</body></html>
