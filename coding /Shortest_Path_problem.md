### DIJKSTRA Implementations

## Problem Statement
You are given an m × n grid. Each cell contains a movement cost. Some cells are blocked.

Starting from (0,0), reach (m-1,n-1) with minimum total movement cost.

Example:
```grid = [
[1, 3, 1, 2],
[2, -1, 2, 1],
[4, 2, 1, 3],
[1, 1, 2, 1]
 ```

## Solution
```java

import java.util.*;

public class ShortestPathGrid {

    // Represents a cell and the total cost to reach it
    static class Cell {
        int row;
        int col;
        int cost;

        Cell(int row, int col, int cost) {
            this.row = row;
            this.col = col;
            this.cost = cost;
        }
    }

    public static int shortestPath(int[][] grid) {

        int m = grid.length;
        int n = grid[0].length;

        // Starting or ending cell cannot be blocked
        if (grid[0][0] == -1 || grid[m - 1][n - 1] == -1) {
            return -1;
        }

        // Distance matrix stores minimum cost to reach each cell
        int[][] dist = new int[m][n];

        for (int[] row : dist) {
            Arrays.fill(row, Integer.MAX_VALUE);
        }

        // Four possible movement directions
        int[] dr = {-1, 1, 0, 0};
        int[] dc = {0, 0, -1, 1};

        // Min Heap: cell with minimum accumulated cost comes first
        PriorityQueue<Cell> pq = new PriorityQueue<>(
            Comparator.comparingInt(cell -> cell.cost)
        );

        // Start from (0,0), including its own cell cost
        dist[0][0] = grid[0][0];
        pq.offer(new Cell(0, 0, grid[0][0]));

        while (!pq.isEmpty()) {

            Cell current = pq.poll();

            int r = current.row;
            int c = current.col;
            int currentCost = current.cost;

            // Ignore outdated entries in the priority queue
            if (currentCost > dist[r][c]) {
                continue;
            }

            // Destination reached with minimum possible cost
            if (r == m - 1 && c == n - 1) {
                return currentCost;
            }

            // Explore all four neighboring cells
            for (int i = 0; i < 4; i++) {

                int nr = r + dr[i];
                int nc = c + dc[i];

                // Check grid boundaries
                if (nr < 0 || nc < 0 || nr >= m || nc >= n) {
                    continue;
                }

                // Skip blocked cells
                if (grid[nr][nc] == -1) {
                    continue;
                }

                // Calculate new path cost
                int newCost = currentCost + grid[nr][nc];

                // Relaxation: update only if a cheaper path is found
                if (newCost < dist[nr][nc]) {

                    dist[nr][nc] = newCost;

                    pq.offer(new Cell(nr, nc, newCost));
                }
            }
        }

        // Destination is unreachable
        return -1;
    }

    public static void main(String[] args) {

        int[][] grid = {
            {1, 3, 1, 2},
            {2, -1, 2, 1},
            {4, 2, 1, 3},
            {1, 1, 2, 1}
        };

        System.out.println(shortestPath(grid));
    }
}

```