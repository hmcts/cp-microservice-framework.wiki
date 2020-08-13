
#### There are two types of envelopes that can be used to request data. See example usage below;

#### Pojo Envelope usage:

    @Handles("example.get-order")
    public Envelope<CakeOrderView> getOrder(final Envelope<SearchCakeOrder> query) {
        return requester.request(query, CakeOrderView.class);
    }

#### JsonEnvelope usage:

    @Handles("example.search-recipes")
    public JsonEnvelope searchRecipes(final JsonEnvelope query) {
        return requester.request(query);
    }
