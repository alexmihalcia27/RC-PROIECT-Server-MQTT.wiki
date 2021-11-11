Modelul descris de standardul **MQTT** funcționează după următoarea secvență de acțiuni:
* un client se conectează la server("**broker**") și își publică mesajele cu o anumita etichetă("**topic**");
* alți clienți se abonează("**subscribe**") la broker, la anumite topicuri;
* brokerul transmite mai departe mesajele cu un anumit topic clienților abonați la acel topic.