A topological sort tree is a very strange and unique data structure that blurs the line between data structure and algorithm. It allows you to insert items into a list and give them dependencies. So you can say "I want this item to always be after this item" or "This one always needs to be between these two." stuff like that. When itterating over the values it just acts like a linked list, but when you add or remove items it must run a sort on all of them.<br><br>

In most languages, you will have to implement topological sorting yourself. This is due to how many different ways there are to do it and the fact that you will only ever need it in very specific situations. The main use for it is task scheduling. If you were to create a to-do list with items that needed to be done before other items it would be a great thing to use. <br><br>

There is not a specific list of operations that are included in a data structure with topological sort functionality but commonly you will be able to iterate over items (O(n)), and insert with constraints (O(n)).<br><br>

Internally the way a topological sort tree works are through nodes that store a value, a link to the next node, and constraints. Here is some python pseudocode for one that uses id's to identify constraints: <br>

```
class tst:
  class Node:
    def __init__(self, id, value, constraints):
      self.id = id
      self.value = value
      self.constraints = constraints
      self.next = None
      self.visited = False
      self.added = False
  
  def __init__(self):
    self.nodes = list()
    self.first = None
    self.id_count = 0

  def _sort(self):
    for node in self.nodes:
      nodes.visited = False
      nodes.added = False
    lastNode = self.first
    for node in self.nodes:
      lastNode = self._add_constraints(node, lastNode):
      if lastNode == None
        return False
    return True

  def _add_constraints(self, node, lastNode):
    if node.visited:
      return None
    if node.added:
      return node
    node.visited = True
    
    for constraint_node in node.constraints
      lastNode = self._add_constraints(constraint_node, lastNode)
      if(lastNode == None):
        return None
    lastNode.next = node
    node.visited = False
    return node

  def add(self, value, constraint_ids):
    constraints = list()
    for node in self.nodes:
      if node.id in constraint_ids:
        constraints.append(node)
    new_node = Node(self.id_count, value, constraints)
    self.nodes.append(new_node)
    
    if(self.first == None):
      self.first == newNode

    if len(self.nodes) > 1 not self._sort():
      self.nodes.remove(new_node)
      self._sort()
      return -1
    else:
      self.id_count += 1
      return new_node.id    
    
  def __itter_(self):
    curr = self.first
    while(curr != None):
      yield curr.value
      curr = curr.next
    
```
