# file-activity-analyzer
“Python project demonstrating filesystem analysis, OOP design, and risk-based reporting for real-world use cases.”

import os
import time
from dataclasses import dataclass

@dataclass
class FileInsight:
    name: str
    size_kb: float
    days_unused: int
    risk_score: int


class FileActivityAnalyzer:
    def __init__(self, directory: str):
        self.directory = directory
        self.current_time = time.time()

    def _calculate_risk(self, size_kb: float, days_unused: int) -> int:
        score = 0
        if size_kb > 500:
            score += 3
        if days_unused > 180:
            score += 4
        if days_unused > 365:
            score += 3
        return min(score, 10)

    def analyze(self):
        insights = []

        for file in os.listdir(self.directory):
            path = os.path.join(self.directory, file)

            if os.path.isfile(path):
                size_kb = os.path.getsize(path) / 1024
                last_access = os.path.getatime(path)
                days_unused = int((self.current_time - last_access) / 86400)

                risk = self._calculate_risk(size_kb, days_unused)

                insights.append(
                    FileInsight(
                        name=file,
                        size_kb=round(size_kb, 2),
                        days_unused=days_unused,
                        risk_score=risk
                    )
                )

        return insights


def generate_report(directory):
    analyzer = FileActivityAnalyzer(directory)
    results = analyzer.analyze()

    print("\nFILE ACTIVITY REPORT")
    print("=" * 50)

    for item in sorted(results, key=lambda x: x.risk_score, reverse=True):
        print(
            f"{item.name:<25} | "
            f"{item.size_kb:>7} KB | "
            f"Unused: {item.days_unused:>4} days | "
            f"Risk: {item.risk_score}/10"
        )

    print("\nAnalysis complete. Make better storage decisions.")


if __name__ == "__main__":
    target_directory = input("Enter directory path to analyze: ").strip()
    if os.path.isdir(target_directory):
        generate_report(target_directory)
    else:
        print("Invalid directory. Even the code knows better.")
