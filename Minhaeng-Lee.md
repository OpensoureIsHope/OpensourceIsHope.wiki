
![![git bash](http://i65.tinypic.com/256sbw9.jpg)

![folder](http://i64.tinypic.com/e0r6mu.jpg)

![](https://scontent-icn1-1.xx.fbcdn.net/v/t1.0-9/15094286_1288988317842288_6318956676383430186_n.jpg?oh=25a69d3b0016b0a2c1345129b881996c&oe=58C561E6)

**java Login activity:**
 `goGithubBtn.setOnClickListener(new View.OnClickListener()`
        `{`
            `public void onClick(View view) {`
                `Intent myIntent = new Intent(Intent.ACTION_VIEW, Uri.parse("https://github.com/OpensoureIsHope/OpensourceIsHope"));`
                `startActivity(myIntent);`
        `}`
        `});`
    `}`
**xml activity_login:**
`  <Button`
            `android:id="@+id/goGitub"`
            `android:layout_width="wrap_content"`
            `android:layout_height="wrap_content"`
            `android:layout_marginTop="50dp"`
            `android:layout_marginLeft="10dp"`
            `android:text="github"/>`


