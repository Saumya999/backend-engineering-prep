# Design an In-Memory File System

## Primary Components
- [ ] Difficulty: Medium–Hard
- [ ] Suggested interview time: 45–60 minutes
- [ ] Primary concepts: Tree, Trie, HashMap, TreeMap, OOP, Thread Safety

## Problem Statement
Design and implement an in-memory file system that simulates the basic functionality of a hierarchical file system.

The file system should maintain directories and files in memory without interacting with the actual operating system's file system.

A file system consists of:
- A root directory /.
- Directories that can contain other directories or files.
- Files that contain textual content.
- Each directory and file has a unique name within its parent directory.
  Implement the following operations:
  Required APIs
+ [ ] mkdir(String path)

    Creates a directory at the specified path.
    
    Example:
    mkdir("/movies/action");
    
    
    Expected structure:
    /
    └── movies/
    └── action/

+ [ ] addContentToFile(String filePath, String content)

    Creates a file if it does not exist and appends the supplied content if it already exists.
    
    Example:
    addContentToFile("/movies/action/movie1.txt", "Disney");
    addContentToFile("/movies/action/movie1.txt", " Pixar");
    
    
    The file should contain:
    Disney Pixar

+ [ ] readContentFromFile(String filePath)

    Returns the complete content of the specified file.
    
    Example:
    readContentFromFile("/movies/action/movie1.txt");
    
    
    Output:
    Disney Pixar

+ [ ] ls(String path)

    Returns the names of files and directories at the specified path in lexicographically sorted order.
    
    Rules:
    - If the path points to a directory, return its immediate children.
      - If the path points to a file, return only the file's name.
      - If the directory is empty, return an empty list.
        Example:
    
    Directory:
    /movies/action/
    movie2.txt
    movie1.txt
    thriller/
    
    
    Output:
    [movie1.txt, movie2.txt, thriller]


+ [ ] Additional requirements / follow-ups
     1. Support arbitrarily nested directories.
     2. Return sorted file and directory names.
     3. Support deletion of files and directories.
     4. Handle concurrent writes safely.
     5. Optimize directory lookup.
     6. Handle invalid paths and attempts to read directories as files

## Solution Discussion

Choosing the right data structure
We can model the file system as a Tree, where every node represents either a directory or a file.

Each directory maintains references to its children.

For efficient lookup and sorted listing, use a TreeMap.
Node structure
We will create a common Node class with two types:

Property	Directory	File
Name	Yes	Yes
Children	Yes	No
Content	No	Yes
Supports nested nodes	Yes	No

Why TreeMap instead of HashMap?
Operation	HashMap	TreeMap
Lookup child	O(1) average	O(log N)
Insert child	O(1) average	O(log N)
Delete child	O(1) average	O(log N)
Sorted listing	O(N log N) sorting	Already sorted

Here, N is the number of immediate children in a directory.

Interview decision: Use TreeMap because sorted listing is a direct requirement. 
It avoids sorting the directory contents every time ls() is called.

```java

import java.util.*;

public class InMemoryFileSystem {

    // Base class representing a file-system node.
    abstract static class Node {
        String name;

        Node(String name) {
            this.name = name;
        }

        abstract boolean isDirectory();
    }

    // Directory node can contain files and other directories.
    static class DirectoryNode extends Node {

        // TreeMap maintains children in lexicographical order.
        TreeMap<String, Node> children = new TreeMap<>();

        DirectoryNode(String name) {
            super(name);
        }

        @Override
        boolean isDirectory() {
            return true;
        }
    }

    // File node stores its textual content.
    static class FileNode extends Node {

        StringBuilder content = new StringBuilder();

        FileNode(String name) {
            super(name);
        }

        @Override
        boolean isDirectory() {
            return false;
        }
    }

    private final DirectoryNode root = new DirectoryNode("");

    // Splits an absolute path into its individual components.
    private String[] parsePath(String path) {

        if (path == null || path.isEmpty() || path.charAt(0) != '/') {
            throw new IllegalArgumentException("Invalid absolute path");
        }

        if (path.equals("/")) {
            return new String[0];
        }

        String[] parts = path.substring(1).split("/", -1);

        // Reject malformed paths such as /a//b or /a/.
        for (String part : parts) {
            if (part.isEmpty() || part.equals(".") || part.equals("..")) {
                throw new IllegalArgumentException("Invalid path: " + path);
            }
        }

        return parts;
    }

    // Returns the node present at the given path.
    private Node findNode(String path) {

        String[] parts = parsePath(path);

        Node current = root;

        for (String part : parts) {

            if (!(current instanceof DirectoryNode)) {
                throw new IllegalArgumentException(
                    "Parent is not a directory"
                );
            }

            DirectoryNode directory = (DirectoryNode) current;

            current = directory.children.get(part);

            if (current == null) {
                return null;
            }
        }

        return current;
    }

    // Creates all missing directories in the given path.
    public synchronized void mkdir(String path) {

        String[] parts = parsePath(path);

        DirectoryNode current = root;

        for (String part : parts) {

            Node child = current.children.get(part);

            if (child == null) {

                DirectoryNode newDirectory =
                    new DirectoryNode(part);

                current.children.put(part, newDirectory);

                current = newDirectory;

            } else if (child instanceof DirectoryNode) {

                current = (DirectoryNode) child;

            } else {

                throw new IllegalArgumentException(
                    "A file already exists with name: " + part
                );
            }
        }
    }

    // Creates a file if missing; otherwise appends content.
    public synchronized void addContentToFile(
            String filePath, String content) {

        if (content == null) {
            throw new IllegalArgumentException("Content cannot be null");
        }

        String[] parts = parsePath(filePath);

        if (parts.length == 0) {
            throw new IllegalArgumentException(
                "Root cannot be a file"
            );
        }

        DirectoryNode parent = root;

        // Traverse until the parent directory.
        for (int i = 0; i < parts.length - 1; i++) {

            Node child = parent.children.get(parts[i]);

            if (child == null) {

                DirectoryNode newDirectory =
                    new DirectoryNode(parts[i]);

                parent.children.put(parts[i], newDirectory);

                parent = newDirectory;

            } else if (child instanceof DirectoryNode) {

                parent = (DirectoryNode) child;

            } else {

                throw new IllegalArgumentException(
                    "Parent component is a file"
                );
            }
        }

        String fileName = parts[parts.length - 1];

        Node existing = parent.children.get(fileName);

        if (existing == null) {

            FileNode newFile = new FileNode(fileName);

            newFile.content.append(content);

            parent.children.put(fileName, newFile);

        } else if (existing instanceof FileNode) {

            FileNode file = (FileNode) existing;

            file.content.append(content);

        } else {

            throw new IllegalArgumentException(
                "A directory already exists with this name"
            );
        }
    }

    // Reads the complete content of a file.
    public synchronized String readContentFromFile(String filePath) {

        Node node = findNode(filePath);

        if (node == null) {
            throw new NoSuchElementException("File does not exist");
        }

        if (node instanceof DirectoryNode) {
            throw new IllegalArgumentException(
                "Cannot read a directory as a file"
            );
        }

        return ((FileNode) node).content.toString();
    }

    // Lists directory children in sorted order.
    public synchronized List<String> ls(String path) {

        Node node = findNode(path);

        if (node == null) {
            throw new NoSuchElementException("Path does not exist");
        }

        // If path is a file, return only its name.
        if (node instanceof FileNode) {
            return Collections.singletonList(node.name);
        }

        DirectoryNode directory = (DirectoryNode) node;

        // TreeMap already maintains sorted order.
        return new ArrayList<>(directory.children.keySet());
    }

    // Deletes a file or an empty directory.
    public synchronized boolean delete(String path) {

        String[] parts = parsePath(path);

        // Root directory cannot be deleted.
        if (parts.length == 0) {
            throw new IllegalArgumentException(
                "Cannot delete root directory"
            );
        }

        DirectoryNode parent = root;

        // Find the parent directory.
        for (int i = 0; i < parts.length - 1; i++) {

            Node child = parent.children.get(parts[i]);

            if (!(child instanceof DirectoryNode)) {
                return false;
            }

            parent = (DirectoryNode) child;
        }

        String targetName = parts[parts.length - 1];

        Node target = parent.children.get(targetName);

        if (target == null) {
            return false;
        }

        // Only empty directories can be deleted.
        if (target instanceof DirectoryNode) {

            DirectoryNode directory = (DirectoryNode) target;

            if (!directory.children.isEmpty()) {
                throw new IllegalStateException(
                    "Directory is not empty"
                );
            }
        }

        parent.children.remove(targetName);

        return true;
    }

    // Deletes a directory recursively, including all descendants.
    public synchronized boolean deleteRecursively(String path) {

        String[] parts = parsePath(path);

        if (parts.length == 0) {
            throw new IllegalArgumentException(
                "Cannot delete root directory"
            );
        }

        DirectoryNode parent = root;

        for (int i = 0; i < parts.length - 1; i++) {

            Node child = parent.children.get(parts[i]);

            if (!(child instanceof DirectoryNode)) {
                return false;
            }

            parent = (DirectoryNode) child;
        }

        return parent.children.remove(parts[parts.length - 1]) != null;
    }

    // Quick demonstration.
    public static void main(String[] args) {

        InMemoryFileSystem fs = new InMemoryFileSystem();

        fs.mkdir("/movies/action");

        fs.addContentToFile(
            "/movies/action/movie1.txt", "Disney"
        );

        fs.addContentToFile(
            "/movies/action/movie1.txt", " Pixar"
        );

        fs.addContentToFile(
            "/movies/action/movie2.txt", "Marvel"
        );

        fs.mkdir("/movies/action/thriller");

        System.out.println(
            fs.readContentFromFile(
                "/movies/action/movie1.txt"
            )
        );

        System.out.println(
            fs.ls("/movies/action")
        );

        System.out.println(
            fs.ls("/movies/action/movie1.txt")
        );

        fs.delete("/movies/action/movie2.txt");

        System.out.println(
            fs.ls("/movies/action")
        );
    }
}

```