# Broadcast Tree Construction using BFS

from collections import deque

def construct_broadcast_tree(network, source):
    visited = set()
    queue = deque([source])
    visited.add(source)

    tree_edges = []
    visit_order = []

    while queue:
        current = queue.popleft()
        visit_order.append(current)

        # Explore all neighbors of the current device
        for neighbor in network[current]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)

                # Add only discovery links to the broadcast tree
                tree_edges.append((current, neighbor))

    return tree_edges, visit_order, visited


def broadcast_message(tree_edges, source, message):
    # Build adjacency list for the broadcast tree
    tree = {}

    for u, v in tree_edges:
        tree.setdefault(u, []).append(v)
        tree.setdefault(v, []).append(u)

    visited = {source}
    queue = deque([source])

    print("\nBroadcasting message:", message)
    print("----------------------------------------")
    print("Message received by:", source)

    while queue:
        current = queue.popleft()

        for neighbor in tree.get(current, []):
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)
                print("Message forwarded:", current, "->", neighbor)
                print("Message received by:", neighbor)

    print("----------------------------------------")
    print("Total devices reached:", len(visited))
    print("Devices reached:", " ".join(sorted(visited)))


# Network topology: hosts and switches are represented as nodes.
# Connections are represented as undirected edges.
network = {
    "S1": ["S2", "S3", "H1"],
    "S2": ["S1", "S3", "H2", "H3"],
    "S3": ["S1", "S2", "S4", "H4"],
    "S4": ["S3", "H5", "H6"],
    "H1": ["S1"],
    "H2": ["S2"],
    "H3": ["S2"],
    "H4": ["S3"],
    "H5": ["S4"],
    "H6": ["S4"]
}

print("BROADCAST TREE SIMULATION")
print("----------------------------------------")
print("Available devices:", ", ".join(sorted(network.keys())))

source = input("Enter source device (for example S1): ").strip().upper()

if source not in network:
    print("Invalid source device.")
else:
    message = input("Enter broadcast message: ")

    tree_edges, visit_order, visited = construct_broadcast_tree(
        network, source
    )

    print("\nConstructed Broadcast Tree")
    print("----------------------------------------")
    for u, v in tree_edges:
        print(u, "-->", v)

    print("\nDevice Visit Order:")
    print(" -> ".join(visit_order))

    print("\nBroadcast Simulation")
    broadcast_message(tree_edges, source, message)

    unreachable = set(network.keys()) - visited

    if unreachable:
        print("\nUnreachable devices:", ", ".join(sorted(unreachable)))
    else:
        print("\nAll devices in the subnet received the broadcast.")
