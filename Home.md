<script src="https://ajax.googleapis.com/ajax/libs/jquery/1.12.2/jquery.min.js"></script>
<script src="https://cdn.auth0.com/w2/auth0-6.7.js"></script>
<script type="text/javascript">
    var auth0 = new Auth0({
        domain : 'ideo.auth0.com',
        clientID : 'MnI2Yv9Rp54TaGKLKCTxklnCqIhIZjub',
        callbackURL : '{YOUR APP URL}',
        callbackOnLocationHash : true
    });

    var result = auth0.parseHash(window.location.hash);

    
    console.log(result)
    
    //use result.id_token to call your rest api

    if (result && result.id_token) {
        auth0.getProfile(result.id_token, function(err, profile) {
            alert('hello ' + profile.name);
        });
        // If offline_access was a requested scope
        // You can grab the result.refresh_token here

    } else if (result && result.error) {
        alert('error: ' + result.error);
    }
</script>
