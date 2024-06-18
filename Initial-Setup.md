![](https://github.com/joehannis/taplist-keg-level-manager/blob/main/images/taplist-keg-level-manager-main.png)

**A paid subscription to [taplist.io](https://taplist.io) is required**

Log into your taplist.io account and select 'Account' in the navigation bar and then 'Integrations'. Create and API key and copy it. The key you need will start with 'secret-'

**Build Instructions**

**Required**

You will need to have [docker](https://www.docker.com) installed on your system

Create a file in a directory of your choice called ```docker-compose.yml```

Paste this into that file:

```
services:
  api:
    image: joehannis/taplist-keg-level-manager:api-latest
    ports:
      - "3000:3000"
    networks:
      - my-network
    environment:
      - VENUE=<INSERT VENUE NAME HERE>
      - AUTH_TOKEN=<INSERT API KEY HERE>
      #Optional
      - BREWFATHER_ID=<INSERT BREWFATHER USER ID HERE>
      - BREWFATHER_API=<INSERT BREWFATHER API KEY HERE>

  frontend:
    image: joehannis/taplist-keg-level-manager:frontend-latest
    ports:
      - "4173:4173"
    depends_on:
      - api
    networks:
      - my-network
    environment:
      - REACT_APP_API_URL=http://localhost:3000
      
networks:
  my-network:
    driver: bridge



```

Insert your venue and API key into the file (do not use any quotation marks). You can optionally add your Brewfather User ID and API Key to use the 'Coming Next' feature.

In your terminal, navigate to the file containing your ```docker-compose.yml``` and run ```docker-compose up -d```

The interface can be accessed at ```http://localhost:4173``` on your local machine or ```<ip_address>:4173``` from another device on the network.

**If you use this and enjoy it, please consider [buying me a beer](https://www.buymeacoffee.com/joehannisjp) 🍺!**
