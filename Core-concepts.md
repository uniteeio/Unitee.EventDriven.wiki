# Les messages

Sont des classes POCO, échangées depuis un service bus. Les messages ont un “sujet” qui sert de discriminant lors la consomation.

# Le publisher

Le publisher est une classe qui permet de publier un message à travers un bus d’événement.

# Les consumers

Les consumers sont des classes capables de consumer un type de message en particulier.

# Le handler

Le handler est la classe capable de rediriger un message vers le handler correct en fonction du sujet.
