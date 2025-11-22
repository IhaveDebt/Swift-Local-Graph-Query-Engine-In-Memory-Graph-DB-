import Foundation

class GraphNode {
    let id: String
    var edges: [GraphNode] = []
    init(id: String) { self.id = id }
}

class GraphDB {
    private var nodes: [String: GraphNode] = [:]
    
    func addNode(_ id: String) {
        nodes[id] = GraphNode(id: id)
    }
    
    func addEdge(from: String, to: String) {
        guard let a = nodes[from], let b = nodes[to] else { return }
        a.edges.append(b)
    }
    
    func shortestPath(from: String, to: String) -> [String] {
        guard let start = nodes[from], let _ = nodes[to] else { return [] }
        var queue: [[GraphNode]] = [[start]]
        var visited: Set<String> = [start.id]
        
        while !queue.isEmpty {
            let path = queue.removeFirst()
            let node = path.last!
            
            if node.id == to { return path.map { $0.id } }
            
            for next in node.edges where !visited.contains(next.id) {
                visited.insert(next.id)
                queue.append(path + [next])
            }
        }
        return []
    }
}

// Demo
let db = GraphDB()
db.addNode("A"); db.addNode("B"); db.addNode("C"); db.addNode("D")
db.addEdge(from: "A", to: "B")
db.addEdge(from: "B", to: "C")
db.addEdge(from: "A", to: "D")
db.addEdge(from: "D", to: "C")

print("Shortest A → C:", db.shortestPath(from: "A", to: "C"))
