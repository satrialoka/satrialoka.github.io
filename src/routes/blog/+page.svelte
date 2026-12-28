<!-- src/routes/blog/+page.svelte -->
<script>
	export let data;
    $: technicalPosts = data.posts.filter(post => post.meta.category === "technical");
</script>

<article>
    <section>
        <h2>Notes and Musings</h2>
        <ul>
            {#each technicalPosts as post}
            <li>
                <div class="blog-post-container">
                    <a  href={post.path} class="blog-post-link">{post.meta.title}</a>
                    <div class="post-meta">{post.meta.date}</div>
                </div>
            </li>
            {/each}
        </ul>
    </section>
</article>

