# 🧮 Graph Analysis Tool

A comprehensive Python tool for analyzing social networks and graph structures, implementing advanced graph theory algorithms for friendship analysis, conspiracy detection, and network visualization.

## ✨ Features

- **Social Network Analysis**: Friendship graph processing and analysis
- **Conspiracy Detection**: Identifies potential conspiracy networks
- **Graph Algorithms**: Advanced graph theory implementations
- **Network Visualization**: Graph structure analysis and plotting
- **Data Processing**: Handles complex graph data formats
- **Statistical Analysis**: Network metrics and measurements

## 🚀 Quick Start

### Prerequisites
- Python 3.x
- Required Python packages (see dependencies)

### Installation
```bash
git clone <your-repo-url>
cd B-CNA-500-MAR-5-1-graphanalysis-adrien.lopez
chmod +x game_of_graphs*
```

### Usage
```bash
# Basic graph analysis
./game_of_graphs [friendship_file] [conspiracy_file]

# Advanced analysis with bonuses
./game_of_graphs_bonuses [friendship_file] [conspiracy_file]

# Run unit tests
./unitests
```

## 🔍 Analysis Capabilities

### Friendship Analysis
- **Graph Construction**: Builds friendship networks from data
- **Connectivity Analysis**: Identifies connected components
- **Centrality Measures**: Finds key nodes in the network
- **Path Analysis**: Calculates shortest paths between nodes

### Conspiracy Detection
- **Pattern Recognition**: Identifies suspicious network patterns
- **Clique Detection**: Finds tightly-knit groups
- **Anomaly Detection**: Spots unusual network structures
- **Risk Assessment**: Evaluates potential conspiracy likelihood

### Network Metrics
- **Degree Centrality**: Node importance based on connections
- **Betweenness Centrality**: Bridge nodes in the network
- **Clustering Coefficient**: Local density measurements
- **Network Diameter**: Longest shortest path in the graph

## 📊 Supported Data Formats

### Friendship Files
```
Alice is friends with Bob
Bob is friends with Charlie
Charlie is friends with Alice
```

### Conspiracy Files
```
Plot1: Alice, Bob, Charlie
Plot2: David, Eve, Frank
```

## 🏗️ Technical Implementation

### Core Algorithms
- **Graph Traversal**: DFS, BFS implementations
- **Shortest Path**: Dijkstra, Floyd-Warshall algorithms
- **Community Detection**: Modularity-based clustering
- **Centrality Computation**: Various centrality measures

### Data Structures
- **Adjacency Lists**: Efficient graph representation
- **Hash Maps**: Fast node and edge lookups
- **Priority Queues**: Optimized algorithm implementations

## 📈 Analysis Features

| Feature | Description |
|---------|-------------|
| **Network Visualization** | Graph plotting and structure display |
| **Statistical Analysis** | Network metrics and measurements |
| **Pattern Detection** | Identifies unusual network patterns |
| **Export Capabilities** | Results in various formats |

## 🧪 Testing

```bash
# Run comprehensive unit tests
./unitests

# Test with sample data
./game_of_graphs test_files/friends_example test_files/plots_example
```

### Test Files
- `friends_example`: Sample friendship data
- `plots_example`: Sample conspiracy data
- `test_plots_1-4`: Various test scenarios
- `wrong_plots_example`: Error handling tests

## 🎯 Use Cases

### Social Network Analysis
- **Friend Recommendations**: Identify potential connections
- **Influence Mapping**: Find key influencers in networks
- **Community Detection**: Group related individuals

### Security Applications
- **Threat Assessment**: Analyze potential security risks
- **Network Monitoring**: Detect suspicious communication patterns
- **Intelligence Analysis**: Process relationship data

### Research Applications
- **Academic Research**: Social network studies
- **Business Intelligence**: Customer relationship analysis
- **Policy Analysis**: Social structure understanding

## 📊 Performance

- **Scalability**: Handles large networks efficiently
- **Memory Usage**: Optimized data structures
- **Processing Speed**: Fast algorithm implementations
- **Accuracy**: High-precision graph analysis

## 🔧 Advanced Features

### Bonus Functionality
- **Advanced Visualization**: Enhanced graph plotting
- **Extended Metrics**: Additional network measurements
- **Custom Analysis**: Configurable analysis parameters
- **Export Options**: Multiple output formats

---

**Built with ❤️ using Python and graph theory algorithms**
