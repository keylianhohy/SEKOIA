# SEKOIA

import { useApp } from "@/lib/AppContext";
import Sidebar from "@/components/Sidebar";
import LoginPage from "@/pages/Login";
import ProfilPage from "@/pages/ProfilPage";
import VeillePage from "@/pages/VeillePage";
import HistoriquePage from "@/pages/HistoriquePage";
import DCEPage from "@/pages/DCEPage";
import RedactionPage from "@/pages/RedactionPage";
import ConcurrencePage from "@/pages/ConcurrencePage";
import PartenariatPage from "@/pages/PartenariatPage";
import SignalementPage from "@/pages/SignalementPage";
import CalendrierPage from "@/pages/CalendrierPage";

const PAGES: Record<string, React.FC> = {
  profil: ProfilPage,
  veille: VeillePage,
  historique: HistoriquePage,
  dce: DCEPage,
  redaction: RedactionPage,
  concurrence: ConcurrencePage,
  partenariat: PartenariatPage,
  signalement: SignalementPage,
  calendrier: CalendrierPage,
};

export default function Index() {
  const { user, currentPage } = useApp();

  if (!user) return <LoginPage />;

  const Page = PAGES[currentPage] || ProfilPage;

  return (
    <div className="flex h-screen overflow-hidden">
      <Sidebar />
      <main className="flex-1 overflow-y-auto p-8 bg-background">
        <Page />
      </main>
    </div>
  );
}
