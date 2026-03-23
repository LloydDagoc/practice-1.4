# Prompt for ChatGPT: Explain My Sidebar Layout Bug So I Can Learn

I am learning HTML and CSS, and I do **not** want you to just fix my code immediately.

I want you to act like a patient frontend mentor.

Please do these things in order:

1. Identify **what is wrong** in my layout.
2. Tell me the **proper CSS term** for the thing causing the problem.
3. Explain **why it happens** in simple beginner-friendly language.
4. Explain the **proper structure** I should follow for a sidebar with:
   - a background image
   - a dark transparent band
   - a logo and brand name centered inside that band
   - the band staying only inside the left sidebar
5. Explain which element should be the **positioning context** and why.
6. Explain the relationship between:
   - `position: absolute`
   - `position: relative`
   - containing block
   - normal document flow
7. Point out the mistake without rewriting everything at first.
8. After the explanation, show me a **small corrected example**.
9. Then give me **3 short practice questions** so I can test if I understood it.
10. Do not skip the reasoning. I want to learn the concept, not just copy the answer.

This is my current code:

## HTML

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Odin Sign Up Page</title>
    <link rel="stylesheet" href="../style/form.css">
</head>
<body>
    <div class="sidebar">
        <div class="overlay">
            <img src="./images/odin-lined.png" alt="Odin Logo" class="logo">
            <h1 class="BrandName">ODIN</h1>
        </div>
    </div>
    <div class="main-container">

    </div>
</body>
</html>
```

## CSS

```css
body{
    display:grid;
    grid-template-columns: 30% 70%;
    height: 100vh;
    margin:0;
}
.sidebar{
    background-image: url(../views/images/halie-west-25xggax4bSA-unsplash.jpg);

    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
}
.overlay{
    position: absolute;
    top: 100px;
    left: 0;
    right: 0;
    display: flex;
    justify-content: center;
    align-items: center;
    background-color: rgb(0,0,0,0.5);
    color: white;
    z-index:1;    
}
.overlay .logo{
    height: 120px;
}
.main-container{
}
```

What I am trying to copy:

- A left sidebar with a full-height image
- A dark semi-transparent strip inside only that sidebar
- The logo and the word "ODIN" centered in that strip
- The right side should stay separate for the form content

What is happening instead:

- The gray overlay stretches across the page instead of staying inside the sidebar

When you explain it, please also tell me:

- What beginners usually call this by mistake
- What the more correct CSS term is
- How to think about parent-child layout relationships when using positioned elements

At the end, summarize the lesson in this format:

`Problem:`
`Cause:`
`Correct term:`
`Rule to remember:`
`Better structure:`
