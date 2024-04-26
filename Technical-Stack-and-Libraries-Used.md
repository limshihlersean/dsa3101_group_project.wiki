# Front-End Technical Stack and Libraries Used:
| Library        | Version   | Description                                                                                              |
|----------------|-----------|----------------------------------------------------------------------------------------------------------|
| Altair         | 5.3.0     | A Python library for declarative statistical visualisation that allows creating interactive visualisations with ease. |
| Attrs          | 23.2.0    | A library for creating classes without boilerplate code, enhancing code readability and maintainability. |
| Blinker        | 1.7.0     | A lightweight event signalling library used for communication between different components in the application. |
| Cachetools     | 5.3.3     | Provides caching mechanisms to improve performance by storing frequently accessed data.                  |
| Certifi        | 2024.2.2  | A library for providing the trusted CA certificates bundle for SSL/TLS connections.                      |
| Click          | 8.1.7     | A Python package for creating command-line interfaces (CLIs) with a simple and intuitive syntax.         |
| Gitdb          | 4.0.11    | Libraries for interacting with Git repositories, useful for version control and collaboration.           |
| GitPython      | 3.1.43    |                                                                                                          |
| Jinja2         | 3.1.3     | A template engine for Python used for generating dynamic content in web applications.                    |
| Markdown-it-py | 3.0.0     | A Markdown parser and renderer for Python, enabling the conversion of Markdown text into HTML.           |
| Matplotlib     | v3.8.4    | A popular plotting library for Python, commonly used for creating static, animated, and interactive visualisations. |
| NumPy          | v1.26.4   | A fundamental package for scientific computing with Python, providing support for arrays, matrices, and mathematical functions. |
| Pandas         | v2.2.1    | A data manipulation and analysis library for Python, offering powerful data structures and operations.    |
| Pydeck         | v0.8.1b0  | A set of Python bindings for Deck.gl, enabling the creation of interactive data visualisations on maps.   |
| Requests       | v2.31.0   | A HTTP library for Python, used for making HTTP requests and handling responses.                         |
| Streamlit      | v1.32.2   | A Python library for building interactive web apps with simple Python scripts, ideal for data-driven applications. |

# Back-End Technical Stack and Libraries Used:
| Library              | Version  | Description                                                                                             |
|----------------------|----------|---------------------------------------------------------------------------------------------------------|
| Blinker              | v1.7.0   | A lightweight event signalling library, also used in the frontend, for efficient communication within the backend components. |
| CatBoost             | v1.2.3   | A gradient boosting library used for machine learning tasks, particularly effective for categorical feature handling. |
| Contourpy            | v1.2.1   | A library for contour plotting and visualisation, enhancing data representation capabilities.          |
| Flask                | v3.0.2   | A micro web framework for Python used for developing web applications with minimalistic yet powerful features. |
| MySQL Connector-Python| v8.3.0  | A Python driver for MySQL databases, facilitating database connectivity and interaction.               |
| Plotly               | v5.20.0  | A plotting library for Python used for creating interactive and visually appealing plots and charts.    |
| Scikit-Learn         | v1.4.2   | A machine learning library for Python, offering a wide range of algorithms and tools for data analysis and modelling. |

# Additional Technologies Used:

Docker: Containerization technology used for packaging the frontend and backend components into isolated environments for deployment and scalability.

Virtual Environment: Used for creating isolated Python environments to manage dependencies and ensure consistency across different environments.

Research Catalyst: Used to deploy application on AWS EC2 Linux instance. Firstly, establishing a secure shell (SSH) connection to the EC2 instance. Then, we use secure copy (SCP) command to securely transfer our project from our local machine to the instance. After that, we proceed to run Docker on the EC2 instance by ensuring Docker is installed and running. Finally, we ran the command “docker-compose up”, which ran our dockerized project on the EC2 instance. By deploying our app, we are able to maintain security and control over the application while allowing authorized users to access and use its functionalities seamlessly.
