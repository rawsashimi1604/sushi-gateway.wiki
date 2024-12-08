Welcome to the Sushi Gateway wiki! The wiki is a one-stop location for all information related to the gateway and configuration.

# Sushi Gateway

Sushi Gateway is a highly configurable Layer 7 API gateway designed with modularity at its core. 

The name "Sushi" reflects its layered, customizable nature, as each "piece" can represent a distinct middleware layer or policy, much like individual sushi components. 

This modularity allows users to add, remove, or adjust functionalities easily through configurable plugins, tailoring the gateway to meet specific needs. 

On the other hand, the Infinity symbol represents an infinite amount of API policy customization, allowing administrators to tailor fine-grained policies.

# Components

Sushi Gateway consists of 2 components: 


| Component     | Function                                                                                                                                              |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Sushi Proxy   | The core API Gateway functionality handling API request routing, load balancing, and the modular plugin architecture, enabling configurable policies. |
| Sushi Manager | Frontend interface to allow administrators to view and manage gateway configurations.                                                                 |

Sushi Proxy – which contains all the backend logic related to API request routing, upstream API load balancing, as well as the modular plugin architecture, which allows configurable policies/plugins to be attached to the API gateway.

Sushi Manager – which contains the user interface to view gateway information and metrics, as well as manage configuration (only for “db” persistence) of the gateway.



