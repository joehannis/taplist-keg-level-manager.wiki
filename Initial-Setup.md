**A paid subscription to [taplist.io](https://taplist.io) is required**

Log into your taplist.io account and select 'Account' in the navigation bar and then 'Integrations'. Create and API key and copy it. The key you need will start with 'secret-'

Run the Taplist Keg Level Manager and enter your venue name and the API Key.

![](https://github.com/joehannis/taplist-keg-level-manager/blob/main/images/taplist-keg-level-manager-first.png)

Your tap information will be populated. Enter the amount you've served from the keg in ml and the tap will be updated. Press 'Reset' to reset to the default full volume for the keg selected.

![](https://github.com/joehannis/taplist-keg-level-manager/blob/main/images/taplist-keg-level-manager-main.png)

**Build Instructions**

**Required**

You will need to have [docker](https://www.docker.com) installed on your system

Create a file in a directory of your choice called ```docker-compose.yml```

Paste this into that file:

```
services:
  db:  # PostgreSQL database service
    image: joehannis/taplist-keg-level-manager:db-latest
    container_name: db-container
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: taplist-keg-level-manager
    ports:
      - "5432:5432"
    networks:
      - my-network
    volumes:
      - ./db-data:/var/lib/postgresql/data
  

  api:
    image: joehannis/taplist-keg-level-manager:api-latest
    container_name: api-container
    ports:
      - "3000:3000"
    networks:
      - my-network

  frontend:
    image: joehannis/taplist-keg-level-manager:frontend-latest
    container_name: frontend-container
    ports:
      - "4173:4173"
    environment:
      REACT_APP_API_URL: http://api-container:3000
    depends_on:
      - api
    networks:
      - my-network

networks:
  my-network:
    driver: bridge
volumes:
  db-data:
```
In your terminal, navigate to the file containing your ```docker-compose.yml``` and run ```docker-compose up -d```

The interface can be accessed at ```http://localhost:4173``` on your local machine or ```<ip_address>:4173``` from another device on the network.

**If you use this and enjoy it, please consider [buying me a beer](https://www.buymeacoffee.com/joehannisjp) 🍺!**
