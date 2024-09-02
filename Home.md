Welcome to the hwinyn wiki!

## Hwinyn

Hwinyn is a simple gateway that serves as an entry point into a system offering HTTP service(s).

## Planned features

- Traffic monitoring
- IP filtering engine
- Data storage in time-series DB with efficient caching
- Data analysis dashboard


### Trafic Monitoring

Each request is logged into a time-series DB, with actions being taken after passing it through a filtering engine.

### Data Analysis

An insightful dashboard containing:
- Requests deets like top requests by IPs, countries, cities, endpoints, devices, etc.
- Interactive charts for the above.
- 2nd order derived insights from the previous point's data.
- An interface to generate a report based on a prompt by the user to understand more about the state of the system.
