# Igra
Labyrinth of Three je jednostavna ali izazovna C igra u kojoj se igrač kreće kroz mrežu polja kako bi stigao do cilja.   Igra se temelji na tri pravila — ako ih prekršiš, gubiš!

#include <stdio.h>
#include <stdlib.h>
#include <time.h>
#include <string.h>

#define MAP_W 9
#define MAP_H 9
#define WALL_PERCENT 25   // procenat polja koji su zidovi (0-100)
#define MAX_MOVES 12

#define EMPTY '.'
#define PLAYER 'P'
#define GOAL 'G'
#define WALL '#'

// ANSI boje
#define COL_RESET "\x1b[0m"
#define COL_PLAYER "\x1b[32m"  // zelena
#define COL_GOAL "\x1b[33m"    // zuta
#define COL_WALL "\x1b[31m"    // crvena
#define COL_EMPTY "\x1b[90m"   // siva
#define COL_PATH "\x1b[36m"    // cijan (hint putevi)
#define COL_VISITED "\x1b[35m" // magenta - opciono za posecena (ne koristimo za sad)

typedef struct { int x, y; } Pos;

void clearScreen() {
    /* ANSI clear screen + move cursor home */
    printf("\x1b[2J\x1b[H");
}

int inBounds(int x, int y) {
    return x >= 0 && x < MAP_W && y >= 0 && y < MAP_H;
}

/* BFS koji popunjava prev matricu (odakle smo dosli do [y][x]) i vraca duzinu puta,
   ili -1 ako nema puta */
int bfs_with_prev(char map[MAP_H][MAP_W], Pos start, Pos goal, Pos prev[MAP_H][MAP_W]) {
    int visited[MAP_H][MAP_W];
    int dist[MAP_H][MAP_W];
    memset(visited, 0, sizeof(visited));
    for (int y = 0; y < MAP_H; y++)
        for (int x = 0; x < MAP_W; x++)
            prev[y][x].x = prev[y][x].y = -1;

    Pos queue[MAP_W * MAP_H];
    int qh = 0, qt = 0;
    queue[qt++] = start;
    visited[start.y][start.x] = 1;
    dist[start.y][start.x] = 0;

    int dirs[4][2] = {{0,-1},{0,1},{-1,0},{1,0}};

    while (qh < qt) {
        Pos p = queue[qh++];
        if (p.x == goal.x && p.y == goal.y) return dist[p.y][p.x];
        for (int i = 0; i < 4; i++) {
            int nx = p.x + dirs[i][0];
            int ny = p.y + dirs[i][1];
            if (!inBounds(nx, ny)) continue;
            if (visited[ny][nx]) continue;
            if (map[ny][nx] == WALL) continue;
            visited[ny][nx] = 1;
            dist[ny][nx] = dist[p.y][p.x] + 1;
            prev[ny][nx] = p;
            queue[qt++] = (Pos){nx, ny};
        }
    }
    return -1;
}

/* Generise mapu dok ne nadje start->goal put <= MAX_MOVES */
void generateValidMap(char map[MAP_H][MAP_W], Pos *start, Pos *goal) {
    while (1) {
        for (int y = 0; y < MAP_H; y++)
            for (int x = 0; x < MAP_W; x++)
                map[y][x] = EMPTY;

        for (int y = 0; y < MAP_H; y++)
            for (int x = 0; x < MAP_W; x++)
                if ((rand() % 100) < WALL_PERCENT) map[y][x] = WALL;

        int sx, sy, gx, gy;
        do { sx = rand() % MAP_W; sy = rand() % MAP_H; } while (map[sy][sx] == WALL);
        do { gx = rand() % MAP_W; gy = rand() % MAP_H; } while ((gx == sx && gy == sy) || map[gy][gx] == WALL);

        map[sy][sx] = PLAYER;
        map[gy][gx] = GOAL;

        Pos s = {sx, sy}, g = {gx, gy};
        Pos prev[MAP_H][MAP_W];
        int sp = bfs_with_prev(map, s, g, prev);
        if (sp != -1 && sp <= MAX_MOVES) {
            *start = s; *goal = g;
            return;
        }
        // inače ponovi generisanje
    }
}

int isVisited(Pos visited[], int count, int x, int y) {
    for (int i = 0; i < count; i++)
        if (visited[i].x == x && visited[i].y == y) return 1;
    return 0;
}

/* Crta mapu u terminalu.
   path_num[y][x] == 0  -> nema hint-a
   path_num[y][x] > 0   -> redni broj na putu (1..N)
*/
void drawMapWithNumbers(char map[MAP_H][MAP_W], int moveNum, int movesLeft, int path_num[MAP_H][MAP_W]) {
    clearScreen();
    printf("Tri Pravila - numerisani hint\n");
    printf("Pravila: 1) Ne staj na prepreku (#)  2) Zavrsiti u <= %d poteza  3) Ne vracaj se na staro polje\n", MAX_MOVES);
    printf("Potez: %d | Preostalo poteza: %d\n\n", moveNum, movesLeft);

    /* Format: svako polje zauzima 3 znaka (npr: ' P ' ili ' 1 ' ili ' . ') za poravnanje */
    for (int y = 0; y < MAP_H; y++) {
        for (int x = 0; x < MAP_W; x++) {
            if (path_num[y][x] > 0 && map[y][x] != PLAYER && map[y][x] != GOAL) {
                /* prikazi broj u cijan boji, poravnano desno u širini 2 */
                printf(COL_PATH "%2d " COL_RESET, path_num[y][x]);
            } else {
                char c = map[y][x];
                if (c == PLAYER) printf(COL_PLAYER " P " COL_RESET);
                else if (c == GOAL) printf(COL_GOAL " G " COL_RESET);
                else if (c == WALL) printf(COL_WALL " # " COL_RESET);
                else printf(COL_EMPTY " . " COL_RESET);
            }
        }
        printf("\n");
    }
    printf("\nKontrole: W/A/S/D | Q = izlaz\n");
}

int main() {
    srand((unsigned)time(NULL));

    while (1) { /* petlja za restart igara */
        char map[MAP_H][MAP_W];
        Pos player, goal;

        generateValidMap(map, &player, &goal);

        Pos visited[MAP_W * MAP_H];
        int visitedCount = 0;
        visited[visitedCount++] = player;

        int moves = 0;
        int gameOver = 0;

        while (!gameOver) {
            int movesLeft = MAX_MOVES - moves;

            /* izracunaj najkraci put i popuni prev */
            Pos prev[MAP_H][MAP_W];
            int dist = bfs_with_prev(map, player, goal, prev);

            /* kreiraj path_num matricu: 0 = nema, >0 = redni broj koraka od P ka G */
            int path_num[MAP_H][MAP_W];
            for (int y = 0; y < MAP_H; y++)
                for (int x = 0; x < MAP_W; x++)
                    path_num[y][x] = 0;

            if (dist != -1) {
                /* rekonstruiši put: sakupljaj od goal ka player pa obrni */
                Pos seq[MAP_W * MAP_H];
                int seq_len = 0;
                Pos cur = goal;
                /* ubaci goal u sekvencu (nećemo numerisati goal), ali pomaže pri rekonstrukciji */
                while (!(cur.x == player.x && cur.y == player.y)) {
                    seq[seq_len++] = cur;
                    Pos p = prev[cur.y][cur.x];
                    if (p.x == -1 && p.y == -1) break; // nema prethodnika
                    cur = p;
                }
                /* sada seq[] sadrzi od goal (prvi element) ka neposrednom susedu player-a (poslednji)
                   obrnemo redosled i dodelimo brojeve: 1 = prvi korak iz player-a */
                int step = 1;
                for (int i = seq_len - 1; i >= 0; i--) {
                    Pos p = seq[i];
                    /* preskoci ako je goal ili player (ne zelimo brojeve na njima) */
                    if (p.x == player.x && p.y == player.y) continue;
                    if (p.x == goal.x && p.y == goal.y) continue;
                    path_num[p.y][p.x] = step++;
                }
            }

            drawMapWithNumbers(map, moves, movesLeft, path_num);

            if (dist == -1) printf("\nHint: Nema puta do cilja.\n");
            else printf("\nHint: Najkraci put ima %d koraka (brojevi vode od P ka G).\n", dist);

            /* provere pobede/poraza */
            if (player.x == goal.x && player.y == goal.y) {
                printf("\n~ Cestitamo! Pobedili ste u %d poteza! ~\n", moves);
                break;
            }
            if (moves >= MAX_MOVES) {
                printf("\nIzgubili ste! Prekoracen broj poteza (%d).\n", MAX_MOVES);
                break;
            }

            printf("Unesite potez: ");
            char c = 0;
            if (scanf(" %c", &c) != 1) c = 0;

            if (c == 'q' || c == 'Q') { gameOver = 1; break; }

            int dx = 0, dy = 0;
            if (c == 'w' || c == 'W') dy = -1;
            else if (c == 's' || c == 'S') dy = 1;
            else if (c == 'a' || c == 'A') dx = -1;
            else if (c == 'd' || c == 'D') dx = 1;
            else continue;

            int nx = player.x + dx;
            int ny = player.y + dy;

            if (!inBounds(nx, ny)) {
                drawMapWithNumbers(map, moves, movesLeft, path_num);
                printf("\nIzgubili ste! Izasli ste van mape.\n");
                break;
            }
            if (map[ny][nx] == WALL) {
                drawMapWithNumbers(map, moves, movesLeft, path_num);
                printf("\nIzgubili ste! Stali ste na prepreku (#).\n");
                break;
            }
            if (isVisited(visited, visitedCount, nx, ny)) {
                drawMapWithNumbers(map, moves, movesLeft, path_num);
                printf("\nIzgubili ste! Vratili ste se na vec poseceno polje.\n");
                break;
            }

            /* pomeri igraca */
            map[player.y][player.x] = EMPTY;
            player.x = nx; player.y = ny;
            map[player.y][player.x] = PLAYER;
            visited[visitedCount++] = player;
            moves++;
        } /* kraj runde */

        /* pitaj za restart */
        printf("\nZelite li da igrate ponovo? (y/n): ");
        char again = 'n';
        if (scanf(" %c", &again) != 1) again = 'n';
        if (again != 'y' && again != 'Y') break;
    } /* kraj petlje za restart */

    printf("\nHvala sto ste igrali!\n");
    return 0;
}
