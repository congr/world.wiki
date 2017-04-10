# network flow  
   source -> sink 총 유량이 얼마인가?
# min-cut  
   edge를 잘라서 source, sink를 각각 다른 집합으로 만드는데, 최소 간선 비용은 얼마인가? == network flow 와 dual관계
# min-vertex-cut  
   edge를 자르는 것이 min-cut인데 v를 단 한번만 지나가라..라는 조건이 있거나, edge가 아닌 vertex를 잘라야 한다면 Vin- Vout으로 나누고 capa를 1로 줌. 나머지 edge는 무한대로 세팅
# bipartite  
   A그룹 B그룹으로 나누어지되, A안에서 a1 -> a2 이런건 없어야 한다. 예를 들면 남자그룹 여자그룹에서 남녀의 최대 그룹 매칭 개수는?
# minimum vertex cover  
   그래프가 bipartite이고 최대매칭개수를 구하는 것이라면 minimum vertex cover와 같다
# maximum independent set  
   min vertex cover와 반대
# MCMF (with spfa)  
   network flow (max flow) 는 dfs or bfs를 돌려서 최대 유량을 알아냄.   

   mcmf는 최소비용 (최대) 유량 이므로 비용이 추가되므로 Dijkstra, Bellman Ford(음수고려), SPFA(음수고려한 O(E)로 돌아가는 shortest path faster algorithm 대박! 94년도에 Fanding daun 이 만듦- 중국인?) 고민되면 그냥 MCMF는 SPFA와 함께...