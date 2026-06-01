
<script>
    let input = $state();
    let def = $state("Default Value");
    let color= $derived.by(()=>{
        if(input==def)
        {
            return 'grey';
        }
        else
        {
            return 'white'; 
        }
    });
</script>

<div style="background-color:{color}; padding: 20px; height:400px;width:100%;">
    <input type="text" bind:value={input} />
    <button onclick={() => def=input} style="">Update</button>
</div>
