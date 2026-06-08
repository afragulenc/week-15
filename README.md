# def dfs(graph, node, visited):
    visited.add(node)

    print(node, end=" ")

    for next_node in graph[node]:
        if next_node not in visited:
            dfs(graph, next_node, visited)


graph = {
    "A": ["B", "C"],
    "B": ["D", "E"],
    "C": ["F"],
    "D": [],
    "E": [],
    "F": []
}

visited = set()

print("DFS Traversal:")
dfs(graph, "A", visited)-15